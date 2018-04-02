# Debian8.9下安装mysql以及配置远程连接的方法

## 安装mysql
执行命令：
```
apt-get install mysql-server mysql-client
```
如果显示无法定位包位置，则执行：
```
apt-get update
```
期间需要设置root密码，密码需要**大小写字母+数字**

## 允许远程连接

### 修改mysql配置文件
执行命令：
```
vi /etc/mysql/my.cnf
```
将文档的
```
bind-address ＝ 127.0.0.1
```
改成
```
bind-address ＝ 0.0.0.0
```
将绑定地址改为0.0.0.0


### 在mysql中修改user表
进入mysql后，执行命令：
```
use mysql
update user set host = '%' where host = '127.0.0.1' and user = 'root'
exit
```
以允许任何主机连接本机的mysql


## 修改防火墙设置

### 开放3306端口
执行命令，开放3306端口，允许进出：
```
iptables -A INPUT -p tcp --dport 3306 -j ACCEPT
iptables -A OUTPUT -p tcp --sport 3306 -j ACCEPT
```

### 检查执行结果
```
iptables -L -n
```

### 重启服务器
可选重启服务器
