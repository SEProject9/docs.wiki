# 安装jdk8

## 本机下载jdk8:

[jdk下载地址](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## 下载完成后,将本地的jdk发送到服务器端的指定目录下:

```
scp jdk-8u171-linux-x64.tar.gz remote_username@remote_ip:remote_folder
```

## 服务器端,解压缩tar.gz文件:

```
tar -zxvf jdk-8u171-linux-x64.tar.gz
```

## 配置环境变量:
### 编辑配置文件

```
vim /etc/profile
```
尾部添加:
```
JAVA_HOME=/home/admin/jdk1.8.0_171
PATH=$JAVA_HOME/bin:$PATH
CLASSPATH=$JAVA_HOME/jre/lib/ext:$JAVA_HOME/lib/tools.jar
export PATH JAVA_HOME CLASSPATH
```
Esc, :wq保存退出

### 配置生效

```
source /etc/profile让profile
```

# 安装tomcat9

## 下载tomcat9

```
wget http://mirror.bit.edu.cn/apache/tomcat/tomcat-9/v9.0.7/bin/apache-tomcat-9.0.7.tar.gz
```

## 解压

```
tar -zxvf apache-tomcat-9.0.7.tar.gz
```

## 启动tomcat

```
cd apache-tomcat-9.0.7/bin
./startup.sh
```

# 部署Java Web项目

打包得到*.war包,上传到服务器:
```
scp *.war root@47.106.137.93:/home/admin/apache-tomcat-9.0.6/webapps
```


# Enjoy


