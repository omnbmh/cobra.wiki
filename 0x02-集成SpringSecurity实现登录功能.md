## 最基本的实现

先使用最简单的方式 来试一下SpringSecurity的魅力

1. 添加 Maven 依赖
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

2. 创建一个Controller 添加一个测试方法

```
@RestController
public class HelloController {

    @RequestMapping("/hello")
    public String hello() {
        return "Hello Cobra!";
    }
}
```

3. application.properties 修改一下服务端口

```
server.port=9999
```

4. 看一下 Spring Application 文件
```
@SpringBootApplication
public class CobraApplication {
    public static void main(String[] args) {
        SpringApplication.run(CobraApplication.class, args);
    }
}
```
5. 启动我们来看一下 访问 http://127.0.0.1:9999/hello 会跳转到 /login 页面 这个页面是Security提供的 试一下 默认用户是 user 密码 在启动日志中 随机生成一个 登录后 跳转到 /hello
```
# 也可以不使用密码 基于 配置文件实现  在 application.properties 中添加
spring.security.user.name=root
spring.security.user.password=123456
spring.security.user.roles=admin
```

