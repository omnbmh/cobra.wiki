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

上节我们在数据库中 创建了三个用户 admin root testuser，我们来给他们赋一个权限

| 用户 | 角色 |
| --- | --- |
|admin | admin |
| root | admin |
| testuser | testuser |

1. 还是从表结构开始 创建表 sys_role 角色表 sys_user_role 用户角色关系表
数据库结构图

2. 使用 mybatis 生成 entity mapper

