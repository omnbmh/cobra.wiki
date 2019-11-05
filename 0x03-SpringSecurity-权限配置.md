我们的应用可以使用用户登录了。下面我们来区分以下权限，不用权限的用户拥有不同的资源访问权限。
为了验证权限 我们修改下 HelloController 如下

```
@RestController
public class HelloController {

    @RequestMapping("/hello")
    public String hello() {
        return "Hello Cobra!";
    }

    @RequestMapping("/admin/hello")
    public String admin_hello() {
        return "Hello Admin Cobra!";
    }

    @RequestMapping("/user/hello")
    public String user_hello() {
        return "Hello User Cobra!";
    }
}
```

上节我们在数据库中 创建了三个用户 admin root testuser，我们来给他们赋一个权限 admin 和 user

| 用户 | 角色 |
| --- | --- |
|admin | admin |
| root | admin |
| testuser | user |

数据库中 角色名 必须增加上 ROLE_ 前缀

1. 还是从表结构开始 创建表 sys_role 角色表 sys_user_role 用户角色关系表
数据库结构图

2. 使用 mybatis 生成 entity mapper

3. 修改下 User 实体，增加上权限属性 增加 roles 属性 修改下 getAuthorities 方法
```
    private List<Role> roles;

    // 获取当前用户对象所具有的角色信息
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        List<SimpleGrantedAuthority> authorities = new ArrayList<SimpleGrantedAuthority>();
        if (roles != null){
            for (Role role :roles){
                authorities.add(new SimpleGrantedAuthority(role.getName()));
            }
        }
        return authorities;
    }
```

4. 修改 UserService 类，从数据库中查询出用户的角色信息 
```
@Service
@Slf4j
public class UserService implements UserDetailsService {
    @Autowired
    UserMapper userMapper;

    @Autowired
    RoleMapper roleMapper;

    @Override
    public UserDetails loadUserByUsername(String s) throws UsernameNotFoundException {

        User user = userMapper.loadUserByUsername(s);
        if (user == null) {
            throw new UsernameNotFoundException("用户不存在!");
        }
        log.info("用户 " + user.getUsername() + "(" + user.getNo() + ") 尝试登录...");
        user.setRoles(roleMapper.getUserRolesByUserNo(user.getNo()));
        return user;
    }
}
```
5. 重写 WebSecurityConfig 中的 configure(HttpSecurity http) 方法
```
@Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .antMatchers("/admin/**").hasRole("admin")
                .antMatchers("/user/**").hasRole("user")
                .anyRequest().authenticated()
                .and()
                .formLogin()
                .loginProcessingUrl("/login").permitAll()
                .and()
                .csrf().disable();
    }
```        

来解释下 用户有 admin 角色 可以访问 /admin/** 的路径 有 user 角色 可以访问 /user/** 的路径 ，anyRequest().authenticated() 其他的路径 登录后 均可访问。

使用默认的login页面

## 动态权限分配 

在一些情况下 我们的路径可能不是固定的 需要动态来调整权限分配      

需要用到两张表 sys_api sys_api_role

1. 创建数据库表 并初始化数据  并生成 mapper entity 
2. 需要自定义 FilterInvocationSecurityMetadataSource 接口的默认实现类 是 DefaultFilterInvocationSecurityMetadataSource 可以参考一下 实现自己的类

主要实现接口中 getAttributes 方法 来判断一个接口请求进来需要哪些角色可以访问

```
@Configuration
public class CobraFilterInvocationSecurityMetadataSource implements FilterInvocationSecurityMetadataSource {
    AntPathMatcher antPathMatcher = new AntPathMatcher();

    @Autowired
    ApiService apiService;

    @Override
    public Collection<ConfigAttribute> getAttributes(Object o) throws IllegalArgumentException {
        String requestUrl = ((FilterInvocation) o).getRequestUrl();
        List<Api> apis = apiService.apiList();
        for (Api api : apis) {
            List<Role> roles = apiService.apiRoles(api.getNo());
            if (antPathMatcher.match(api.getPattern(), requestUrl) && roles.size() > 0) {
                String[] roleArr = new String[roles.size()];
                for (int i = 0; i < roles.size(); i++) {
                    roleArr[i] = roles.get(i).getName();
                }
                return SecurityConfig.createList(roleArr);
            }
        }
        return SecurityConfig.createList("ROLE_LOGIN");
    }

    @Override
    public Collection<ConfigAttribute> getAllConfigAttributes() {
        return null;
    }

    @Override
    public boolean supports(Class<?> aClass) {
        return FilterInvocation.class.isAssignableFrom(aClass);
    }
}
```

3. 需要自定义 AccessDecisionManager 的 decide 方法 来判断当前角色是否有权限

主要代码如下

```
@Configuration
public class CobraAccessDecisionManager implements AccessDecisionManager {
    @Override
    public void decide(Authentication authentication, Object o, Collection<ConfigAttribute> collection) throws AccessDeniedException, InsufficientAuthenticationException {
        Collection<? extends GrantedAuthority> auths = authentication.getAuthorities();
        for (ConfigAttribute ca : collection) {
            if ("ROLE_LOGIN".equals(ca.getAttribute()) && authentication instanceof UsernamePasswordAuthenticationToken) {
                return;
            }
            for (GrantedAuthority ga : auths) {
                if (ca.getAttribute().equals(ga.getAuthority())) {
                    return;
                }
            }
        }
        throw new AccessDeniedException("权限不足");
    }

    @Override
    public boolean supports(ConfigAttribute configAttribute) {
        return true;
    }

    @Override
    public boolean supports(Class<?> aClass) {
        return true;
    }
}
```
                                                                                                                                                                                                                                                                                                                                                                                                                                                                    