# ZeroJudge 架設教程（Ubuntu 24.04，不需要虛擬機）

## 前言

目前 ZeroJudge 只有 [GitHub 上的 repo](https://github.com/jiangsir/ZeroJudge)，原始碼是完整的，但官方 README 只提供打包好的 VirtualBox 虛擬機（ova 檔）。這份教程教你直接在 Ubuntu 上架設 ZeroJudge，**完全不需要 VirtualBox，也不需要下載官方的虛擬機映像檔**。

舊版教程雖然也是直接裝在 Server 上，但評分用的 LXC 容器還是得從官方 ova 裡拆出來。那個容器是 Ubuntu 18.04 做的，所以才會出現 `GLIBC_2.34 not found` 這類錯誤。新版改成自己建一個跟主機同版本的 LXC 容器，問題從根本消失。

這份教程在 2026 年 12 月用 **Ubuntu 24.04 LTS (amd64)** 從頭走過一遍：C、C++、Java、Python 送出 a001 都拿到 AC，錯誤答案和編譯錯誤也判得正確。其他版本或 Arm 架構還沒試過，歡迎回報。建議用一台全新安裝的 Ubuntu Server 24.04 架設。

測試時的版本是 ZeroJudge 3.5.1 與 ZeroJudge_Server 3.5（`setup.py` 會自動抓最新版）。

## 架設前須知

- **系統**：Ubuntu Server 24.04 LTS，實體機、VPS 或雲端主機都可以。Windows 使用者想在自己電腦上試，請看[附錄 A：Windows 用 WSL2](#附錄-awindows-用-wsl2)。
- **硬體**：建議至少 2 核心、4 GB 記憶體、20 GB 硬碟。
- 下面所有指令都用**有 sudo 權限的一般帳號**執行，不需要用 root 登入（很多雲端主機預設也不開放 root 用 SSH 登入）。
- 角括號 `<...>` 代表要換成你自己的值，例如 `<資料庫密碼>`。
- **名稱請照抄**：ZeroJudge 的安裝程式寫死了幾個名稱，包括系統帳號 `zero`、Tomcat 的群組和服務名稱 `tomcat9`、資料庫名稱 `zerojudge`、LXC 容器名稱 `lxc-ALL`。改名的話，網頁上的「重新啟動」、權限設定等功能會壞掉。

## 架設步驟

### 1. 安裝必要套件

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git wget nano rsync openssh-client \
  python3 python3-fire python3-bs4 python3-lxml \
  default-jdk-headless ant g++ \
  mysql-server \
  lxc lxc-templates debootstrap
```

說明：

- Ubuntu 24.04 不再允許用 `sudo pip install` 裝系統套件（會出現 `externally-managed-environment` 錯誤），所以 Python 套件改用 apt 安裝。
- `g++` 一定要事先裝好。ZeroJudge_Server 的安裝流程會在背景執行 `apt-get install g++`，那時候如果跳出確認提示，安裝會卡住。

### 2. 建立 `zero` 帳號與 `tomcat9` 帳號

ZeroJudge 預設用 `zero` 這個系統帳號管理測資資料夾，所以建立一個同名帳號，之後的步驟都用它來做：

```bash
sudo adduser zero
sudo usermod -aG sudo zero
```

建立 Tomcat 專用的帳號和群組。群組名稱必須跟等一下的 systemd 服務名稱一樣（`tomcat9`），因為 ZeroJudge 是用 `zero` 所在的 tomcat 群組名稱來重新啟動 Tomcat：

```bash
sudo groupadd --system tomcat9
sudo useradd --system -g tomcat9 -d /var/lib/tomcat9 -s /usr/sbin/nologin tomcat9
sudo usermod -aG tomcat9 zero
```

切換成 `zero`（或重新用 `zero` SSH 登入）：

```bash
sudo su - zero
```

### 3. 設定 MySQL

ZeroJudge 內附的 MySQL 驅動程式（Connector/J 5.1.5）很舊，只認得 `mysql_native_password` 這種登入方式。MySQL 8.0 預設用的是新的方式，不改的話網站會出現 `Client does not support authentication protocol requested by server`，連不上資料庫。

```bash
sudo tee /etc/mysql/mysql.conf.d/zerojudge.cnf > /dev/null <<'EOF'
[mysqld]
# ZeroJudge 內附的 MySQL Connector/J 5.1.5 只支援 mysql_native_password
default_authentication_plugin=mysql_native_password
EOF
sudo systemctl restart mysql
```

建立 ZeroJudge 用的資料庫帳號。Ubuntu 上的 MySQL root 預設是用系統帳號驗證，直接 `sudo mysql` 就能進去，不需要另外設 root 密碼：

```bash
sudo mysql
```

```sql
CREATE USER 'zero'@'localhost' IDENTIFIED WITH mysql_native_password BY '<資料庫密碼>';
-- 資料庫名稱一定要叫 zerojudge，安裝程式寫死了這個名字
CREATE DATABASE zerojudge;
GRANT ALL PRIVILEGES ON zerojudge.* TO 'zero'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> 資料庫密碼不要包含單引號 `'`，ZeroJudge 的安裝程式會用單引號把密碼包起來。

### 4. 安裝 Tomcat 9

舊版教程用的 Tomcat 8.5 已經在 2024 年 3 月停止維護。ZeroJudge 用的是 `javax.servlet`，只能跑在 Tomcat 9 以前的版本（Tomcat 10 以後改成 `jakarta`，ZeroJudge 跑不起來），所以用目前仍有維護的 Tomcat 9。Ubuntu 24.04 的 apt 已經沒有 `tomcat9` 套件，所以從 Apache 官方下載。

先到 [Tomcat 9 下載頁](https://tomcat.apache.org/download-90.cgi) 看最新的 9.0.x 版本號，填進 `TOMCAT_VER`。下載網址用 `archive.apache.org`，它會保留所有舊版本，之後再照教程做也不會 404：

```bash
TOMCAT_VER=9.0.125
cd /tmp
wget https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VER}/bin/apache-tomcat-${TOMCAT_VER}.tar.gz
wget https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VER}/bin/apache-tomcat-${TOMCAT_VER}.tar.gz.sha512
# 檢查檔案沒有損壞，應該要顯示 OK
sha512sum -c apache-tomcat-${TOMCAT_VER}.tar.gz.sha512
```

解壓縮並設定權限。ZeroJudge 的安裝程式會去 `/var/lib/tomcat9` 部署網站、去 `/usr/share/tomcat9/lib` 找 Tomcat 的函式庫，所以用一個捷徑把兩個路徑指到同一個地方：

```bash
sudo mkdir -p /var/lib/tomcat9
sudo tar xzf apache-tomcat-${TOMCAT_VER}.tar.gz -C /var/lib/tomcat9 --strip-components=1
sudo ln -sfn /var/lib/tomcat9 /usr/share/tomcat9
sudo mkdir -p /var/lib/tomcat9/conf/Catalina/localhost
cd /var/lib/tomcat9
sudo chown -R root:tomcat9 .
sudo chmod -R g+r conf
sudo chmod g+x conf
sudo chown -R tomcat9:tomcat9 webapps work temp logs conf/Catalina
# 刪掉用不到的範例網站
sudo rm -rf webapps/examples webapps/docs
```

建立 systemd 服務：

```bash
sudo nano /etc/systemd/system/tomcat9.service
```

貼上下面的內容。`JAVA_HOME` 用 `/usr/lib/jvm/default-java`，它永遠指向系統預設的 Java，不用自己查版本號（舊版教程在路徑後面多了一個空格和 `/jre`，Java 11 以後已經沒有 `jre` 資料夾了）：

```ini
[Unit]
Description=Apache Tomcat 9 (ZeroJudge)
After=network.target mysql.service

[Service]
Type=forking
User=tomcat9
Group=tomcat9
UMask=0007

Environment=JAVA_HOME=/usr/lib/jvm/default-java
Environment=CATALINA_PID=/var/lib/tomcat9/temp/tomcat.pid
Environment=CATALINA_HOME=/var/lib/tomcat9
Environment=CATALINA_BASE=/var/lib/tomcat9
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/var/lib/tomcat9/bin/startup.sh
ExecStop=/var/lib/tomcat9/bin/shutdown.sh

Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

ZeroJudge_Server 會到 `/etc/init.d/` 找名字開頭是 `tomcat` 的檔案，用它來判斷 Tomcat 的名稱，找不到的話權限設定那一段會失敗。建立一個轉給 systemd 的小檔案。開頭那段 `### BEGIN INIT INFO` 不能省略，少了它下一步的 `systemctl enable` 會失敗，Tomcat 就不會啟動，也不會開機自動啟動：

```bash
sudo tee /etc/init.d/tomcat9 > /dev/null <<'EOF'
#!/bin/sh
### BEGIN INIT INFO
# Provides:          tomcat9
# Required-Start:    $remote_fs $network
# Required-Stop:     $remote_fs $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Apache Tomcat 9 (ZeroJudge)
### END INIT INFO
# ZeroJudge_Server 會在 /etc/init.d/ 找 tomcat* 來判斷 Tomcat 名稱。
# 真正的服務由 systemd 的 tomcat9.service 管理，這裡只是轉交給 systemctl。
exec systemctl "$1" tomcat9
EOF
sudo chmod 755 /etc/init.d/tomcat9
```

啟動 Tomcat 並設定開機自動啟動：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat9
sudo systemctl status tomcat9
```

`status` 應該顯示 `enabled` 和 `active (running)`。如果是 `disabled` 和 `inactive (dead)`，代表上一步 `enable` 失敗了，請往上看它的錯誤訊息；最常見的是 `/etc/init.d/tomcat9` 少了 `### BEGIN INIT INFO` 那段，補上後再執行一次 `sudo systemctl enable --now tomcat9`。

確認有在跑（應該看到 `HTTP/1.1 200`）：

```bash
curl -I http://127.0.0.1:8080
```

用瀏覽器打開 `http://<Server IP>:8080` 會看到 Tomcat 的預設頁面（版本號會跟圖上不同）。看不到的話，檢查防火牆有沒有開 8080 port，例如 `sudo ufw allow 8080/tcp`。

![image](https://github.com/269Seahorse/ZeroJudge-Setup/blob/main/tomcat.png?raw=true)

### 5. 建立評分用的 LXC 容器

學生送出的程式碼會在一個叫 `lxc-ALL` 的 LXC 容器裡編譯和執行，和主機隔開。舊版教程是從官方虛擬機裡把這個容器拆出來；這裡改成自己建一個，而且和主機用**同一個 Ubuntu 版本**。ZeroJudge_Server 會在主機上編譯評分用的 `shell.exe` 再丟進容器執行，版本一致就不會再出現 `GLIBC_2.34 not found`。

建立容器（第一次會下載整套 Ubuntu，要等幾分鐘）：

```bash
sudo lxc-create -n lxc-ALL -t ubuntu -- -r $(lsb_release -cs)
sudo lxc-start -n lxc-ALL
sudo lxc-info -n lxc-ALL
```

`lxc-info` 應該顯示 `State: RUNNING`，並且有一個 `10.0.3.x` 的 IP。

在容器裡安裝編譯器。`--no-install-recommends` 很重要，不加的話 Free Pascal 會順便裝一大堆圖形介面套件：

```bash
sudo lxc-attach -n lxc-ALL -- apt-get update
sudo lxc-attach -n lxc-ALL -- env DEBIAN_FRONTEND=noninteractive \
  apt-get install -y --no-install-recommends \
  sudo gcc g++ libc6-dev binutils default-jdk-headless fp-compiler fp-units-rtl python3
```

容器範本會建立一個密碼是 `ubuntu` 的 `ubuntu` 帳號，用不到，刪掉：

```bash
sudo lxc-attach -n lxc-ALL -- userdel -r ubuntu
```

確認各語言都能用：

```bash
sudo lxc-attach -n lxc-ALL -- bash -c 'gcc --version | head -1; g++ --version | head -1; javac -version; fpc -iV; python3 --version'
```

最後，**把容器的網路關掉**並設定開機自動啟動。評分容器不需要上網，關掉可以避免學生的程式連到外面（ZeroJudge 有擋 C/C++ 的 socket，但沒有擋 Python）：

```bash
sudo lxc-stop -n lxc-ALL
sudo cp /var/lib/lxc/lxc-ALL/config /var/lib/lxc/lxc-ALL/config.bak
sudo sed -i 's/^lxc.net.0.type = veth/lxc.net.0.type = empty/; /^lxc.net.0.\(hwaddr\|link\|flags\)/d' /var/lib/lxc/lxc-ALL/config
echo 'lxc.start.auto = 1' | sudo tee -a /var/lib/lxc/lxc-ALL/config
sudo lxc-start -n lxc-ALL
```

> 以後要在容器裡多裝套件，先 `sudo lxc-stop -n lxc-ALL`，用 `config.bak` 蓋回 `config` 恢復網路，裝完再照上面重新關掉。

### 6. 給 tomcat9 sudo 權限

ZeroJudge 和 ZeroJudge_Server 跑在 Tomcat 裡面，評分時要用 `sudo` 進入 LXC 容器、搬移測資、調整權限，所以 `tomcat9` 帳號需要免密碼的 sudo。請用 `/etc/sudoers.d/` 新增設定，不要直接改 `/etc/sudoers`（舊版教程這一步在一般帳號下直接 `nano /etc/sudoers`，會沒有權限存檔）：

```bash
echo 'tomcat9 ALL=(ALL:ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/zerojudge
sudo chmod 440 /etc/sudoers.d/zerojudge
sudo visudo -c
```

`visudo -c` 應該顯示每個檔案都 `parsed OK`。

> **注意**：這等於讓 Tomcat 擁有 root 權限，官方虛擬機也是這樣設定。請務必在第 8 步修改預設密碼，並且不要把 Tomcat 管理頁面開放到網路上。

### 7. 安裝 ZeroJudge

**用 `zero` 帳號、在家目錄執行**（安裝程式會在目前所在的資料夾搬移檔案，不在家目錄執行會失敗）：

```bash
cd ~
git clone https://github.com/jiangsir/ZeroJudge.git
sudo python3 ZeroJudge/setup.py install --dbpass '<資料庫密碼>' --dbuser zero
```

安裝程式會自動下載最新版的 ZeroJudge 和 ZeroJudge_Server 原始碼、編譯、部署到 Tomcat、建立資料表、設定測資資料夾的權限，最後重新啟動 Tomcat，大約要幾分鐘。

過程中會印出很多訊息，其中幾行 `return:1` 的 `ALTER TABLE ...` 是升級舊資料庫用的指令，全新安裝時失敗是正常的。

### 8. 首次設定

ZeroJudge 預設認為裁判機在 `http://127.0.0.1/ZeroJudge_Server/`（80 port），而我們的 Tomcat 在 8080 port，所以要修改裁判機網址。

同時設定哪些 IP 可以用管理員身分登入。預設只允許 `192.168.1.0/24`，請改成你自己電腦的 IP（[查詢目前 IP](https://ifconfig.me)），多個 IP 用逗號隔開、**不要加空格**。不建議用 `0.0.0.0/0` 開放所有人，因為預設管理員密碼是公開的。

```bash
sudo mysql zerojudge -e "UPDATE appconfigs SET serverUrl='http://127.0.0.1:8080/ZeroJudge_Server/', manager_ip='[127.0.0.1/32,<你電腦的IP>/32]';"
sudo systemctl restart tomcat9
```

等 Tomcat 重新啟動完（大約 20 秒），打開 `http://<Server IP>:8080`，用預設管理員帳號登入：

```text
帳號 zero
密碼 !@#$zerojudge
```

**登入後請馬上修改密碼。**

> 舊版教程要手動貼一大段 `ServerConfig.xml`，現在不需要了：裁判機沒有這個檔案時會用內建的預設值，內容和那段設定一樣，而且只允許本機（127.0.0.1）呼叫裁判機，比舊版的 `0.0.0.0/0` 安全。另外那個檔案放在網站資料夾裡，每次升級都會被刪掉。

### 9. 測試評分

到題目 a001，分別用 C、C++、Java、Python 送出下面這種程式，應該都會得到 AC：

```c
#include<stdio.h>
int main() {
  char s[9999];
  while (scanf("%s", s) != EOF) {
    printf("hello, %s\n", s);
  }
  return 0;
}
```

恭喜，你完成 ZeroJudge 的架設了！

## 之後要升級 ZeroJudge

用 `zero` 帳號在家目錄重跑一次第 7 步的安裝指令即可，它會保留資料庫和測資，只更新程式：

```bash
cd ~
sudo python3 ZeroJudge/setup.py install --dbpass '<資料庫密碼>' --dbuser zero
```

## 進階設定（選用）

### 修改裁判機設定

裁判機的設定頁面在 `http://127.0.0.1:8080/ZeroJudge_Server/`，只開放本機連線。可以在這裡修改編譯器顯示的版本號（預設寫的是 gcc 7.4.0 這些舊版本，實際用的是容器裡的版本）、開啟 Pascal 等。從自己電腦用 SSH 通道連進去：

```bash
ssh -L 8080:127.0.0.1:8080 zero@<Server IP>
```

然後在自己電腦的瀏覽器打開 `http://127.0.0.1:8080/ZeroJudge_Server/`。

### Tomcat 管理頁面

ZeroJudge 本身用不到 Tomcat 的管理頁面（Manager），不需要的話可以跳過。要用的話：

```bash
sudo nano /var/lib/tomcat9/conf/tomcat-users.xml
```

在 `<tomcat-users>` 跟 `</tomcat-users>` 之間加上：

```xml
<role rolename="manager-gui" />
<role rolename="admin-gui" />
<user username="admin" password="<一個夠強的密碼>" roles="manager-gui,admin-gui" />
```

管理頁面預設只允許本機連線。舊版教程是把整段限制註解掉，等於開放全世界連進來；建議改成只多允許你自己的 IP。編輯這兩個檔案：

```bash
sudo nano /var/lib/tomcat9/webapps/manager/META-INF/context.xml
sudo nano /var/lib/tomcat9/webapps/host-manager/META-INF/context.xml
```

在 `allow="..."` 後面加上你的 IP（點要寫成 `\.`），例如你的 IP 是 `203.0.113.5`：

```xml
<Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1|203\.0\.113\.5" />
```

最後 `sudo systemctl restart tomcat9`。

## 常見問題

**網站顯示「無法連接資料庫」，log 裡有 `Client does not support authentication protocol`**

第 3 步的 `zerojudge.cnf` 沒有生效。確認檔案存在、重新啟動 MySQL，並確認 `zero` 帳號是用 `mysql_native_password` 建立的：

```bash
sudo mysql -e "SELECT @@default_authentication_plugin; SELECT user, plugin FROM mysql.user WHERE user='zero';"
```

**送出程式後一直是「等待中」或 SE**

依序檢查容器有沒有在跑（`sudo lxc-info -n lxc-ALL`）、第 8 步的 `serverUrl` 有沒有改成 8080，再看 Tomcat 的 log：

```bash
sudo tail -n 100 /var/lib/tomcat9/logs/catalina.out
```

**`/shell.exe: ... version 'GLIBC_2.34' not found`**

這是舊版教程從官方虛擬機拆出 Ubuntu 18.04 容器才會遇到的問題。照新版第 5 步重建一個跟主機同版本的容器即可。不要再用 glibc-all-in-one 把新版 glibc 複製進容器，容易把容器弄壞。

**執行 `setup.py` 出現 `ModuleNotFoundError: No module named 'pipes'`**

代表系統的 Python 是 3.13 以後的版本（Ubuntu 24.04 預設是 3.12，不會遇到）。請使用 Ubuntu 24.04 預設的 Python。

## 附錄 A：Windows 用 WSL2

如果只是想在自己的 Windows 電腦上試玩，可以用 WSL2，不用另外裝 VirtualBox。

> 這一段**還沒有實際測試過**，步驟是依照 WSL2 的官方功能寫的，歡迎回報結果。

1. 用系統管理員身分開啟 PowerShell，安裝 Ubuntu 24.04：

   ```powershell
   wsl --install -d Ubuntu-24.04
   ```

2. 確認 WSL 裡有啟用 systemd（新版 Ubuntu 預設已開啟）。在 Ubuntu 裡執行：

   ```bash
   cat /etc/wsl.conf
   ```

   應該看到 `systemd=true`。沒有的話加上：

   ```bash
   sudo tee /etc/wsl.conf > /dev/null <<'EOF'
   [boot]
   systemd=true
   EOF
   ```

   然後在 PowerShell 執行 `wsl --shutdown`，再重新打開 Ubuntu。

3. 照上面第 1 到第 9 步做，Server IP 換成 `localhost`。第 8 步的 `manager_ip` 只要 `[127.0.0.1/32]`，然後在 Windows 的瀏覽器打開 `http://localhost:8080`。

WSL2 關掉後網站就停了，正式上線請用一台真正的 Ubuntu Server。

## 和舊版教程的差異

- 不再下載官方虛擬機 ova，也不需要 `gdown`、`libguestfs-tools`、`guestmount`。評分容器改用 `lxc-create` 自己建，和主機同版本，`GLIBC_2.34` 錯誤和 glibc-all-in-one 的修補都不需要了。
- 系統改成 Ubuntu 24.04，Python 套件改用 apt 安裝。
- Tomcat 8.5（已停止維護）改成 Tomcat 9，從 Apache 官方 archive 下載並檢查 sha512，repo 裡不再附 Tomcat 壓縮檔。
- 修正 `JAVA_HOME` 寫錯的問題（多了空格和 `/jre`）。
- 帳號和群組改成 ZeroJudge 安裝程式預期的名稱（`zero`、`tomcat9`），網頁上的重新啟動和權限設定才會正常。測資資料夾的權限也會自動設定好，不用再手動 `chown`。
- 新增 MySQL 登入方式的設定，避免舊驅動程式連不上 MySQL 8.0。
- 標明資料庫名稱一定要是 `zerojudge`。
- sudo 設定改放 `/etc/sudoers.d/`，修正舊版在一般帳號下改不了 `/etc/sudoers` 的問題。
- 不用再手動貼 `ServerConfig.xml`。裁判機網址和管理員 IP 改用一行 SQL 設定，也不再建議開放 `0.0.0.0/0`。
- 評分容器預設關掉網路，並且開機自動啟動。
- Tomcat 管理頁面改成選用，而且不再整段開放到網路上。
