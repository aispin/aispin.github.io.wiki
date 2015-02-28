### windows下安装mongodb

1. 去官网下载那个msi文件安装mongodb

  默认安装在C:\Program Files\MongoDB 2.6 Standard

2. 添加环境变量

  将C:\Program Files\MongoDB 2.6 Standard\bin添加到系统环境变量中

3. 创建mongodb的配置文件及相关目录

  新建配置文件：c:\Users\用户名\mongodb.conf，添加以下内容：
  ```
  dbpath=c:\Users\用户名\mongodb\data
  
  #where to log
  logpath=c:\Users\用户名\mongodb\log\db.log

  logappend=true
  ```

4. 安装为windows服务

  mongod --config /c/Users/用户名/mongodb.conf --install

5. 启动服务

  net start MongoDB