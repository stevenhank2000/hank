Docker + Nginx 實作練習
一、專案介紹

本專案主要練習使用 Docker 建立 Nginx Web Server，並透過 Docker Container 進入容器內修改 HTML 網頁內容，最後使用 curl 驗證修改結果。

練習目標
在 Ubuntu Linux 安裝 Docker。
使用 Docker 建立 Nginx Web Server。
使用 curl 驗證 Nginx 預設網頁。
進入 Docker Container 修改 index.html。
再次使用 curl 驗證修改後的網頁內容。
二、安裝 Docker
1. 更新套件
bash
sudo apt update

2. 安裝 Docker
bash
sudo apt install docker.io -y

3. 啟動 Docker
bash
sudo systemctl start docker
sudo systemctl enable docker

4. 確認 Docker 安裝成功
bash
docker --version


確認 Docker 狀態：

bash
sudo systemctl status docker

三、建立 Nginx Docker Container
1. 下載 Nginx Image
bash
sudo docker pull nginx

2. 建立並啟動 Nginx Container
bash
sudo docker run -d --name my-nginx -p 8080:80 nginx


參數說明：

參數	說明
-d	背景執行
--name my-nginx	設定容器名稱
-p 8080:80	主機 8080 Port 對應容器 80 Port
nginx	使用 Nginx Image
3. 確認 Container 是否啟動
bash
sudo docker ps

四、第一次使用 curl 驗證 Nginx

執行：

bash
curl http://localhost:8080


預期會看到：

HTML
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working.</p>


代表 Nginx 已經成功啟動。

五、進入 Docker Container 修改 index.html
1. 進入容器
bash
sudo docker exec -it my-nginx bash

2. 進入 Nginx 網頁目錄
bash
cd /usr/share/nginx/html

3. 查看原始檔案
bash
ls -l

4. 修改 index.html
bash
cat > /usr/share/nginx/html/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>My Docker Nginx</title>
</head>
<body>
    <h1>Hello Docker!</h1>
    <p>This is my customized Nginx web page.</p>
    <p>Docker Nginx Server is working!</p>
</body>
</html>
EOF

5. 確認修改內容
bash
cat /usr/share/nginx/html/index.html

6. 離開容器
bash
exit

六、第二次使用 curl 驗證修改結果

回到 Ubuntu 主機執行：

bash
curl http://localhost:8080


預期結果：

HTML
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>My Docker Nginx</title>
</head>
<body>
    <h1>Hello Docker!</h1>
    <p>This is my customized Nginx web page.</p>
    <p>Docker Nginx Server is working!</p>
</body>
</html>


代表已經成功修改 Nginx 網頁內容。

也可以使用瀏覽器開啟：

http://localhost:8080

七、Docker 常用指令
指令	功能
docker --version	查看 Docker 版本
docker pull nginx	下載 Nginx Image
docker images	查看本機 Image
docker ps	查看執行中的 Container
docker ps -a	查看所有 Container
docker exec -it my-nginx bash	進入 Container
docker stop my-nginx	停止 Container
docker start my-nginx	啟動 Container
docker rm my-nginx	刪除 Container
八、實驗心得

透過這次實作，我學習到 Docker 的基本操作流程，包含安裝 Docker、下載 Image、建立 Container，以及使用 Port Mapping 讓外部主機可以存取容器內的 Nginx Web Server。

此外，也實際練習使用 docker exec 進入容器，修改 /usr/share/nginx/html/index.html，並透過 curl 驗證修改後的 HTML 內容。

這次實作讓我更了解 Docker Image 與 Container 的基本概念，以及如何利用 Docker 快速建立 Web Server。

九、使用環境
OS：Ubuntu Linux
Container Platform：Docker
Web Server：Nginx
Testing Tool：curl
HTML：HTML5
