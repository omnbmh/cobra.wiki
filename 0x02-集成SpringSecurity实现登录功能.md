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

## 基于内存用户的认证

可以继承 WebSecurityConfigurerAdapter 来进行自定义的认证配置 

```
# 新增 WebSecurityConfig
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Bean
    PasswordEncoder passwordEncoder() {
        return NoOpPasswordEncoder.getInstance();
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.inMemoryAuthentication()
                .withUser("admin").password("123456").roles("admin", "user")
                .and()
                .withUser("testuser").password("123456").roles("user");
    }
}
```
* 新增了 admin testuser 两个用户
* 配置文件的用户会失效
* passwordEncoder 方法定义了 用户密码的加密方式 先使用不加密
* 通过重写 configure 方法实现了内存用户登录

## 基于数据库用户的认证

真实的项目中用户是会增长的，也有状态，通过配置文件 或者 内存设置肯定不可以，接下来我们来基于mysql库实现认证。