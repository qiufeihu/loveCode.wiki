### 1.Spring Boot 搭建
推荐入门视频：[2小时学会SpringBoot](http://www.imooc.com/learn/767)

推荐使用IDEA

1.操作步骤会下次写....


### 2.Spring Boot 打包运行与部署

##### 启动命令：
``` 
Java -jar your.jar #前台运行
```
``` 
java -jar yourapp.jar &  #前台运行 
```
``` 
java -jar yourapp.jar --server.port=8888 #制定端口 
```
##### 关闭进程
```
ps -ef|grep java
kill -9 [进程ID]
```

##### Linux部署

启动脚本：
```
#!/bin/bash  
nohup java -jar yourapp.jar --server.port=8888 &  
```

关闭脚本：
```
#!/bin/bash  
PID=$(ps -ef | grep yourapp.jar | grep -v grep | awk '{ print $2 }')  
if [ -z "$PID" ]  
then  
    echo Application is already stopped  
else  
    echo kill $PID  
    kill $PID  
fi 
```

重新启动脚本：
```
#!/bin/bash  
echo stop application  
source stop.sh  
echo start application  
source start.sh
```
### 3.Spring Boot jpa

