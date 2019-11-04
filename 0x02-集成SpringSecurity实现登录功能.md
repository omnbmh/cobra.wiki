## 准备

先使用最简单的方式 来试一下SpringSecurity的没理

### Maven 依赖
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

### 创建一个Controller

```
@RestController
public class HelloController {

    @RequestMapping("/hello")
    public String hello() {
        return "Hello Cobra!";
    }
}
```

### application.properties 修改一下服务端口

```
server.port=9999
```

### Spring Application 启动 这个文件生成后 基本不会在变化 
```
@SpringBootApplication
public class CobraApplication {
    public static void main(String[] args) {
        SpringApplication.run(CobraApplication.class, args);
    }
}
```