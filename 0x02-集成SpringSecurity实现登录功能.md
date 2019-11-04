## 最基本的默认用户实现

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

1. 继承 WebSecurityConfigurerAdapter 来进行自定义的认证配置 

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

2. 重新启动，我们来看一下 访问 http://127.0.0.1:9999/hello 使用内存用户 登录 跳转到 /hello 成功。


## 基于数据库用户的认证

真实的项目中用户是会增长的，也有状态，通过配置文件 或者 内存设置肯定不可以，接下来我们来基于mysql库实现认证。

数据库表结构截图

1. 来看一下maven依赖
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>1.3.2</version>
</dependency>
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid</artifactId>
    <version>1.1.10</version>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
```
2. 在配置文件中 application.properties 加上 mysql 的 配置
```
spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/cobra
spring.datasource.username=cobra
spring.datasource.password=123456
```
3. 先把数据库建出来 并生成 mybatis 的  entity mapper。

由于我把 mapper 文件，生成在 src/main/resources 目录 需要在配置文件中  application.properties 添加 mybatis mapper 的位置

```
mybatis.mapper-locations=classpath:mapping/*.xml
```

4. 修改 User 实体，实现 UserDetails 接口

重写以下 7 个方法

| 方法名 | 解释|
| --- | --- |
| getAuthorities | 获取当前用户的角色权限信息 |
| getPassword | 获取当前用户密码 |
| getUsername | 获取当前用户名 |
| isAccountNonExpired | 当前用户是否过期 |
| isAccountNonLocked | 当前用户是否锁定 |
| isCredentialsNonExpired | 当前用户密码是否过期 |
| isEnabled | 当前用户是否启用 |

主要代码如下 

```
public class User implements UserDetails {
    private Long id;

    private String no;

    private String username;

    private String psswd;

    private Boolean isEnable;

    private Boolean isLocked;

    private Date createAt;

    private String creator;

    private Date modifyAt;

    private String modifier;

    private String remark;

    private Boolean delFlag;

    ...

    // 获取当前用户对象所具有的角色信息
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        List<SimpleGrantedAuthority> authorities = new ArrayList<SimpleGrantedAuthority>();
        return authorities;
    }

    @Override
    public String getPassword() {
        return psswd;
    }

    @Override
    public String getUsername() {
        return username;
    }

    // 账户不过期
    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    // 账户是否锁定
    @Override
    public boolean isAccountNonLocked() {
        return !isLocked;
    }

    // 证书不过期
    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    // 是否启用
    @Override
    public boolean isEnabled() {
        return isEnable;
    }

    ...
}
```

5. 创建 UserService 实现 UserDetailService 接口

实现接口的 loadUserByUsername 方法，来从数据库中获取用户。

主要代码如下：

```
@Service
public class UserService implements UserDetailsService {
    @Autowired
    UserMapper userMapper;

    @Override
    public UserDetails loadUserByUsername(String s) throws UsernameNotFoundException {

        User user = userMapper.loadUserByUsername(s);
        if (user == null) {
            throw new UsernameNotFoundException("用户不存在!");
        }
        return user;
    }
}
```

6. 最后我们来修改下 WebSecurityConfig 改一下 configure 方法 ，将方法内容 改为如下

```
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    UserService userService;

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(10);// 密码强度 10
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userService);
    }
}
```

在上面的方法中 我们增加了1个Bean PasswordEncoder ，来加密密码，更安全。

7. 重新启动，我们来看一下 访问 http://127.0.0.1:9999/hello 使用数据库中的用户 登录 跳转到 /hello 成功。 