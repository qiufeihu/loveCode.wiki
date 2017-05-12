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

##### pom.xml

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
```
##### yml
```
#数据库配置
spring:
  datasource:
    driver-class-name: com.mysql.jdbc.Driver  #数据库驱动
    url: jdbc:mysql://127.0.0.1:3306/db_p2p   #数据库连接
    username: root  #用户
    password: 123456 #密码
  jpa:
    hibernate:
      ddl-auto: update  # validate | update | create | create-drop
    show-sql: true  #格式化sql输出
```
#### Java代码

##### 实体类
命名规范realName 到数据库为 real_name
```
@Entity
public class User {

    @Id
    @GeneratedValue
    private Integer id;

    private String username;

    private String password;

    private String mobile;

    private String realName;

    private String idCard;

    private Integer roleId;

    private Date createTime;

    //.... GET和SET方法
}
```
##### Dao 方法必须继承JpaRepository
```
public interface UserDao extends JpaRepository<User,Integer> {

    //根据手机号和密码查询
    public User findUserByMobileAndPassword(String mobile,String password);
}
```




 