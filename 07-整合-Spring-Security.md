- [七 整合 Spring Security](#七-整合-spring-security)
  - [1 `Spring Security`简介](#1-spring-security简介)
  - [2 历史](#2-历史)
  - [3 同款产品对比](#3-同款产品对比)
    - [3.1 `Spring Security`](#31-spring-security)
    - [3.2 `Shiro`](#32-shiro)
    - [3.3 `Spring-Security`和`shiro`对比](#33-spring-security和shiro对比)
  - [4 `Spring Security`实现权限](#4-spring-security实现权限)
  - [5 `Spirng Security`入门](#5-spirng-security入门)
    - [5.1 创建`spring-security`模块](#51-创建spring-security模块)
    - [5.2 依赖](#52-依赖)
    - [5.3 新建配置类](#53-新建配置类)
    - [5.4 `service-system`模块引入](#54-service-system模块引入)
    - [5.5 启动项目测试](#55-启动项目测试)
  - [6 用户认证](#6-用户认证)
    - [6.1 用户认证核心组件](#61-用户认证核心组件)
    - [6.2 `Authentication`中有什么信息?](#62-authentication中有什么信息)
    - [6.3 如何进行用户认证](#63-如何进行用户认证)
    - [6.4 加密器`PasswordEncoder`](#64-加密器passwordencoder)
    - [6.5 用户对象`UserDetails`](#65-用户对象userdetails)
    - [6.6 业务对象`UserDetailsService`](#66-业务对象userdetailsservice)
    - [6.7 自定义用户认证接口`TokenLoginFilter`](#67-自定义用户认证接口tokenloginfilter)
    - [6.8 认证解析`token`](#68-认证解析token)
    - [6.9 认证解析`token`](#69-认证解析token)
    - [6.10 通过`swagger`测试登录](#610-通过swagger测试登录)
  - [7 用户授权](#7-用户授权)
    - [7.1 修改`loadUserByUsername`接口方法](#71-修改loaduserbyusername接口方法)
    - [7.2 配置`redis`](#72-配置redis)
    - [7.3 修改`TokenLoginFilter`登录成功方法](#73-修改tokenloginfilter登录成功方法)
    - [7.4 修改`TokenAuthenticationFitler`](#74-修改tokenauthenticationfitler)
    - [7.5 修改配置类](#75-修改配置类)
    - [7.6 `service-system`模块添加`redis`配置](#76-service-system模块添加redis配置)
    - [7.7 控制`controller`层接口权限](#77-控制controller层接口权限)
    - [7.8 测试服务器端权限](#78-测试服务器端权限)
      - [7.8.1 用户无法登录-修改规则--`validate.js`](#781-用户无法登录-修改规则--validatejs)
    - [7.9 异常处理](#79-异常处理)

# 七 整合 Spring Security

```
git checkout -b 7.0.0_spring-security
```



## 1 `Spring Security`简介

- `Spring`是非常流行和成功的`Java`应用开发框架，`Spring Security`正是`Spring`家族中的成员。`Spring Security`基于`Spring`框架，提供了一套`Web`应用安全性的完整解决方案
- 正如你可能找到的关于安全方面的两个核心功能是

1. 认证
2. 授权

- 一般来说，`Web`应用的安全性包括`**用户认证（Authentication）和 用户授权（Authorization）**`两个部分，这两点也是`Spring Security`重要核心功能

1. 用户认证: 验证某个用户是否为系统中的合法主体，也就是说用户能否访问该系统。用户认证一般要求提供`用户名`和`密码`，系统通过校验用户名和密码来完成认证过程（通俗点来说就是系统认为用户是否能登录）
2. 用户授权：指的是验证某个用户能否有权限执行某个操作。在一个系统中，不同用户所具有的权限是不同的。比如对一个文件来说，有的用户只能进行读取，而有的用户可以进行修改。一般来说，系统会为不同的用户分配不同的角色，而每个角色则对应一系列的权限（通俗点来讲就是系统判断用户是否有权限去做某些事情）



## 2 历史

- `Spring Security`开始于`2003`年年底，`Spring`的`acegi`安全系统。起因是`Spring`开发者邮件列表中的一个问题，有人提问是否考虑提供一个基于`Spring`的安全实现
- `Spring Security`以`The Acegi Security System for Spring`的名字始于`2013`年晚些时候。一个问题提交到`Spring`开发者的邮件列表，询问是否已经有考虑一个机遇`Spring`的安全性社区实现。那时候`Spring`的社区相对较小（相对现在）。实现上`Spring`自己在`2013`年只是一个存在于`ScourseForge`的项目，这个问题的回答是一个值得研究的领域，虽然目前时间的缺乏组织了我们对它的探索
- 考虑到这一点，一个简单的安全实现建成但是并没有发布，几周后，`Spring`社区的其他成员询问了安全性，这次这个代码被发送给他们。其他几个请求也跟随而来。到`2014`年一月大约有`20万`人使用了这个代码。这些创作者的人提出一个`SourceForge`项目加入是为了，这是在`2004`三月正式成立
- 在早些时候，这个项目没有任何自己的验证模块，身份验证过程依赖于容器管理的安全性和`Acegi`安全性。而不是专注于授权。开始的时候这很适合，但是越来越多的用户请求额外的容器支持。容器特定的认证领域接口的基本限制变得清晰。还有一个相关的问题增加新的日期的路径，这是最终用户的困惑和错误配置的常见问题
- `Acegi`安全特定的认证服务介绍。大约一年后，`Acegi`安全正式成为了`Spring`框架的子项目。`1.0.0`最终版本是出版于`2006`，在超过两年半的大量生产的软件项目和数以百计的改进和积极利用社区的贡献
- `Acegi`安全`2007`年底正式成为了`Spring`组合项目，更名为`Srping Security`



## 3 同款产品对比

### 3.1 `Spring Security`

- `Spring`技术栈的组成部分: `https://spring.io/projects/spring-security`
- `Spring-Security`特点

1. 和`Spring`无缝整合
2. 全面的权限控制
3. 专门为`Web`开发而设计

1. 1. 旧版本不能脱离`Web`环境使用
   2. 新版本对整个框架进行了分层抽取，分成了核心模块和`Web`模块。单独引入核心模块就可以脱离`Web`环境

1. 重量级



### 3.2 `Shiro`

- `Apache`旗下的轻量级权限控制框架
- 特点

1. 轻量级。`Shiro`主张的理念是把复杂的事情变简单，针对对性能有更高的要求的互联网应用有更好表现
2. 通用性

1. 1. 好处：不局限于`Web`环境，可以脱离`Web`环境使用
   2. 缺陷：在`Web`环境下一些特定的需求需要手动编写代码定制



### 3.3 `Spring-Security`和`shiro`对比

- `Spring Security`是`Spirng`家族中的一个安全管理框架，实际上，在`Srping Boot`出现之前，`Srping Security`就已经发展了多年了，但是使用的并不多，安全管理这个领域，一直是`Shiro`的天下
- 相对于`Shiro`，在`SSM`中整合`Spring Security`都是比较麻烦的操作，所以，`Spring Security`虽然功能比`Shiro`强大，但是使用反而没有`Shiro`多（`Shiro`虽然功能没有`Spring Security`多，但是对于大部分项目而言，`Shiro`也够用了）
- 自从有了`Spring Boot`之后，`Spring Boot`对于`Spring Security`提供了自动化配置方案，可以使用更少的配置来使用`Spring Security`
- 因此，一般来说，常见的安全管理技术栈的组合是这样的

1. `SSM`+`Shiro`
2. `Spring Boot/Spring Cloud`+`Spring Security`

- 以上只是一个推荐的组合，如果单纯从技术上来说，无论怎么组合，都是可以运行的



## 4 `Spring Security`实现权限

- 要对`Web`资源进行保护，最好的办法莫过于`Filter`
- 要想对方法调用进行保护，最好的办法莫过于`AOP`
- `Spirng Security`进行认证和鉴权的时候，就是利用一系列的`Filter`来进行拦截

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669036415675-7a183fea-b19c-4043-bc6b-31f4e723ac1d.png)

- 如图所示，一个请求想要访问到`API`就会从左到右经过蓝线框里的过滤器，其中**绿色部分是负责认证的过滤器，蓝色部分是负责异常处理，橙色部分则是负责授权。**进行一系列拦截最终访问到我们的`API`
- 这里面我们只需要重点关注两个过滤器即可：`UsernamePasswordAuthenticationFilter`负责登录认证，`FilterSecurityInterceptor`负责权限授权
- 说明：`Spring Security`的核心逻辑全在这一套过滤器中，过滤器里会调用各种组件完成功能，掌握了这些过滤器和组件你就掌握了`Spring Security`，这个框架的使用方式就是对这些过滤器和组件进行扩展



## 5 `Spirng Security`入门

- 我们在现有的项目基础上做集成，`Spring Security`权限控制部分也是公共模块，后续哪个`service`服务模块需要，直接引入即可
- 后续我们的`Spring Cloud`微服务项目可能就基于该权限系统开发，因此我们要做好技术扩展



### 5.1 创建`spring-security`模块

- 在`common`模块下创建`spring-security`公共模块

### 5.2 依赖

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.atguigu</groupId>
        <artifactId>common</artifactId>
        <version>1.0</version>
    </parent>

    <version>1.0</version>
    <artifactId>spring-security</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>common-util</artifactId>
            <version>1.0</version>
        </dependency>
         <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>model</artifactId>
            <version>1.0</version>
        </dependency>
        <!-- Spring Security依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
			<scope>provided </scope>
		</dependency>
    </dependencies>

</project>
```



### 5.3 新建配置类

```java
package com.atguigu.system.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;

/**
 * Spring Security 配置类
 *
 * @author 陈江林
 * @date 2022/11/21 21:33
 */
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    
}
```



### 5.4 `service-system`模块引入

- 在`service-system`引入权限模块

```xml
<dependency>
    <groupId>com.atguigu</groupId>
    <artifactId>spring-security</artifactId>
    <version>1.0</version>
</dependency>
```



### 5.5 启动项目测试

- 自动跳转到登录页面

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669038858160-b6ed9288-abf2-4ab7-8165-0221baed08c3.png)

- 默认的用户名：user
- 密码在项目启动的时候在控制台会打印，注意每次启动的时候密码会发生变化

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669038858229-255dc420-e9a8-4382-b7a8-61fcfb487fff.png)



## 6 用户认证

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669039601643-8ea43a0f-683f-4bef-a179-1920c382087c.png)

### 6.1 用户认证核心组件

- 我们系统中会有许多用户，确认当前是哪个用户正在使用我们的系统就是登录认证的最终目的。这里我们就提取除了一个核心概念：**当前登录用户/当前认证用户。**整个系统安全都是围绕当前登录用户展开的，这个不难理解，要是当前登录用户都不能确认了，那`A`下了一个订单，下到了`B`的账户就乱套了。这一概念在`Spring Security`中体现就是`Authenticatoin`，它存储了认证信息，代表当前登录用户
- 我们在程序中如何获取并使用它呢？我们需要通过`securityContext`来获取`Authentication`，`SecurityContext`就是我们的上下文对象! 这个上下文对象则是交由`SecurityContextHolder`进行管理，你可以在程序任何地方使用它

```java
Authenticaton authentication = SecurityContextHolder.getContext().getAuthentication();
```

`SecurityContextHolder`原理非常简单，就是使用`ThreadLocal`来保证一个线程中传递同一个对象



`**Spring Security**`**中三个核心组件**

1. `Authenticaton`**：**存储了认证信息，代表当前登录用户
2. `SecurityContext`：上下文对象，用来获取`Authenticatoin`
3. `SecurityContextHolder`：上下文管理对象，用来在程序任何地方获取`SecurityContext`



### 6.2 `Authentication`中有什么信息?

1. `Principal`：用户信息，没有认证时一般是用户名，认证后一般是用户对象
2. `Credenttials`：用户凭证，一般是密码
3. `Authorities`：用户权限



### 6.3 如何进行用户认证

- `Spring Security`是怎么进行用户认证的呢？
- `AuthenticatoinManager`就是`Spring Security`用于执行身份验证的组件，只需要调用它的`authenticate`方法即可完成认证。`Spring Security`默认的认证方式就是在`UsernamePasswordAuthenticationFilter`这个过滤器中进行认证，该过滤器负责认证逻辑
- `Spring Security`用户认证关键代码如下：

```java
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
...省略其他代码

    // 传递过来的用户名
    String username = authentication.getName();
    // 调用UserDetailService的方法，通过用户名查询出用户对象UserDetail（查询不出来UserDetailService则会抛出异常）
    UserDetails userDetails = this.getUserDetailsService().loadUserByUsername(username);
    String presentedPassword = authentication.getCredentials().toString();

    // 传递过来的密码
    String password = authentication.getCredentials().toString();
    // 使用密码解析器PasswordEncoder传递过来的密码是否和真实的用户密码匹配
    if (!passwordEncoder.matches(password, userDetails.getPassword())) {
        // 密码错误则抛出异常
        throw new BadCredentialsException("错误信息...");
    }

    // 注意哦，这里返回的已认证Authentication，是将整个UserDetails放进去充当Principal
    UsernamePasswordAuthenticationToken result = new UsernamePasswordAuthenticationToken(userDetails,
            authentication.getCredentials(), userDetails.getAuthorities());
    return result;

...省略其他代码
}
```

`UserDetailsService`、`UserDetails`、`PasswordEncoder`，这三个组件`Spring Security`都有默认实现，这一般都满足不了我们实际需求，所以这里我们自己来实现这些组件



### 6.4 加密器`PasswordEncoder`

- 采用`bCrypt`加密

```java
package com.atguigu.system.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

/**
 * Spring Security 配置类
 *
 * @author 陈江林
 * @date 2022/11/21 21:33
 */
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    /**
     * 加密方式
     *
     * @return {@link PasswordEncoder}
     */
    @Bean
    public PasswordEncoder bCryptPasswordEncoder() {
        return new BCryptPasswordEncoder();
    }

}
```

- 用户登录

```java
@Autowired
private PasswordEncoder passwordEncoder;
// 判断密码是否一致
String password = loginVo.getPassword();
String encode = passwordEncoder.encode(password);
if (encode.equals(sysUser.getPassword())) {
    throw new GuiguException(ResultCodeEnum.FAIL.getCode(), "密码不一致!");
}
```

- 保存用户

```java
@ApiOperation("用户保存")
@PostMapping("/save")
public Result save(@RequestBody SysUser sysUser) {
    if (0 != sysUserService.count(new LambdaQueryWrapper<SysUser>()
            .eq(SysUser::getUsername, sysUser.getUsername()))) {
        return Result.fail().message("用户名称已存在!");
    }

    if (0 != sysUserService.count(new LambdaQueryWrapper<SysUser>()
            .eq(SysUser::getPhone, sysUser.getPhone()))) {
        return Result.fail().message("手机号码已存在!");
    }

    if (0 != sysUserService.count(new LambdaQueryWrapper<SysUser>()
            .eq(SysUser::getName, sysUser.getName()))) {
        return Result.fail().message("昵称已存在!");
    }

    // 密码加密
    sysUser.setPassword(passwordEncoder.encode(sysUser.getPassword()));
    if (sysUserService.save(sysUser)) {
        return Result.ok();
    } else {
        return Result.fail();
    }
}
```

### 6.5 用户对象`UserDetails`

- 该接口就是用户对象，它提供了用户的一些通用属性，源码如下

```java
public interface UserDetails extends Serializable {
	/**
     * 用户权限集合（这个权限对象现在不管它，到权限时我会讲解）
     */
    Collection<? extends GrantedAuthority> getAuthorities();
    /**
     * 用户密码
     */
    String getPassword();
    /**
     * 用户名
     */
    String getUsername();
    /**
     * 用户没过期返回true，反之则false
     */
    boolean isAccountNonExpired();
    /**
     * 用户没锁定返回true，反之则false
     */
    boolean isAccountNonLocked();
    /**
     * 用户凭据(通常为密码)没过期返回true，反之则false
     */
    boolean isCredentialsNonExpired();
    /**
     * 用户是启用状态返回true，反之则false
     */
    boolean isEnabled();
}
```

- 实际开发中我们的用户属性各种各样，这些默认属性可能是满足不了，所以我们一般会自己实现该接口，然后设置好我们实际的用户实体对象。实现此接口要重写很多方法比较麻烦，我们可以继承`Spring Security`提供的`org.springframework.security.core.userdetails.User`类，该类实现了`UserDetails`接口拜我们省去了重写方法的工作



- 新建`CustomUser`对象

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669233158431-863c277e-9578-4af5-96c6-043445e3d2d0.png)

```java
package com.atguigu.system.custom;

import com.atguigu.model.system.SysUser;
import lombok.Getter;
import lombok.Setter;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.User;

import java.util.Collection;

/**
 * 自定义用户类
 * 
 * @author 陈江林
 * @date 2022/11/22 23:32
 */
@Getter
@Setter
public class CustomUser extends User {

    private SysUser sysUser;

    public CustomUser(SysUser sysUser, Collection<? extends GrantedAuthority> authorities) {
        super(sysUser.getUsername(), sysUser.getPassword(), authorities);
        this.sysUser = sysUser;
    }

}
```



### 6.6 业务对象`UserDetailsService`

- 该接口只有一个方法

```java
public interface UserDetailsService {
    /**
     * 根据用户名获取用户对象（获取不到直接抛异常）
     */
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

- 新建`UserDetailsServiceImpl`类，实现`UserDetailsService`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669233188435-8cd9c13f-d537-4439-a0ee-d76806874421.png)

```java
package com.atguigu.system.service.impl;

import com.atguigu.model.system.SysUser;
import com.atguigu.system.custom.CustomUser;
import com.atguigu.system.service.SysUserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Component;

import java.util.Collections;

/**
 * @author 陈江林
 * @date 2022/11/23 00:11
 */
@Component
public class UserDetailsServiceImpl implements UserDetailsService {

    @Autowired
    private SysUserService sysUserService;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        SysUser sysUser = sysUserService.getByUsername(username);
        if (null == sysUser) {
            throw new UsernameNotFoundException("用户名不存在!");
        }

        if (sysUser.getStatus() == 0) {
            throw new RuntimeException("账号已停用!");
        }

        return new CustomUser(sysUser, Collections.emptyList());
    }

}
```

- `AuthenticationManager`校验所调用的三个组件我们就已经做好实现了



### 6.7 自定义用户认证接口`TokenLoginFilter`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669233257184-7dff9db6-312a-4c6b-9c60-fa6da17b2df5.png)

```java
package com.atguigu.system.filter;

import com.atguigu.common.result.Result;
import com.atguigu.common.result.ResultCodeEnum;
import com.atguigu.common.utils.JwtHelper;
import com.atguigu.common.utils.ResponseUtil;
import com.atguigu.model.vo.LoginVo;
import com.atguigu.system.custom.CustomUser;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.security.web.util.matcher.AntPathRequestMatcher;

import javax.servlet.FilterChain;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

/**
 * @author 陈江林
 * @date 2022/11/23 00:14
 */
public class TokenLoginFilter extends UsernamePasswordAuthenticationFilter {

    public TokenLoginFilter(AuthenticationManager authenticationManager) {
        this.setAuthenticationManager(authenticationManager);
        this.setPostOnly(false);
        // 指定登录接口及提交方式，可以指定任意路径
        this.setRequiresAuthenticationRequestMatcher(
                new AntPathRequestMatcher("/admin/system/index/login", "POST")
        );
    }

    /**
     * 登录认证
     *
     * @param req
     * @param res
     * @return
     * @throws AuthenticationException
     */
    @Override
    public Authentication attemptAuthentication(HttpServletRequest req, HttpServletResponse res)
            throws AuthenticationException {
        try {
            LoginVo loginVo = new ObjectMapper().readValue(req.getInputStream(), LoginVo.class);
            Authentication authenticationToken = new UsernamePasswordAuthenticationToken(loginVo.getUsername(), loginVo.getPassword());
            return this.getAuthenticationManager().authenticate(authenticationToken);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    /**
     * 登录成功
     *
     * @param request
     * @param response
     * @param chain
     * @param auth
     * @throws IOException
     * @throws ServletException
     */
    @Override
    protected void successfulAuthentication(HttpServletRequest request, HttpServletResponse response, FilterChain chain,
                                            Authentication auth) throws IOException, ServletException {
        // 获取认证对象
        CustomUser customUser = (CustomUser) auth.getPrincipal();
        // 生成 token
        String token = JwtHelper.createToken(customUser.getSysUser().getId(), customUser.getSysUser().getUsername());
        // 返回
        Map<String, Object> map = new HashMap<>();
        map.put("token", token);
        ResponseUtil.out(response, Result.ok(map));
    }

    /**
     * 登录失败
     *
     * @param request
     * @param response
     * @param e
     * @throws IOException
     * @throws ServletException
     */
    @Override
    protected void unsuccessfulAuthentication(HttpServletRequest request, HttpServletResponse response,
                                              AuthenticationException e) throws IOException, ServletException {
        if (e.getCause() instanceof RuntimeException) {
            ResponseUtil.out(response, Result.build(null, 204, e.getMessage()));
        } else {
            ResponseUtil.out(response, Result.build(null, ResultCodeEnum.LOGIN_MOBLE_ERROR));
        }
    }

}
```



- 新建工具类`ResponseUtil`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669233290207-7c4af3e3-1868-464b-b8b1-d728f18d56b0.png)

```java
package com.atguigu.common.utils;

import com.atguigu.common.result.Result;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;

import javax.servlet.http.HttpServletResponse;
import java.io.IOException;

/**
 * 返回工具类
 *
 * @author 陈江林
 * @date 2022/11/23 00:21
 */
public class ResponseUtil {

    public static void out(HttpServletResponse response, Result r) {
        ObjectMapper mapper = new ObjectMapper();
        response.setStatus(HttpStatus.OK.value());
        response.setContentType(MediaType.APPLICATION_JSON_UTF8_VALUE);
        try {
            mapper.writeValue(response.getWriter(), r);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

}
```



### 6.8 认证解析`token`

- 因为用户登录状态在`token`中存储在客户端，所以每次请求接口请求携带`token`，后台通过自定义`token`过滤器拦截解析`token`完成认证并填充用户信息实体

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669233325818-5952eb37-fc35-4a1b-8eae-fc6ed0e55757.png)

```java
package com.atguigu.system.filter;

import com.atguigu.common.result.Result;
import com.atguigu.common.result.ResultCodeEnum;
import com.atguigu.common.utils.JwtHelper;
import com.atguigu.common.utils.ResponseUtil;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import javax.servlet.FilterChain;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Collections;

/**
 * 认证解析过滤器
 *
 * @author 陈江林
 * @date 2022/11/23 00:23
 */
public class TokenAuthenticationFilter extends OncePerRequestFilter {
    public TokenAuthenticationFilter() {

    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        logger.info("uri:" + request.getRequestURI());
        // 如果是登录接口，直接放行
        if ("/admin/system/index/login".equals(request.getRequestURI())) {
            chain.doFilter(request, response);
            return;
        }

        UsernamePasswordAuthenticationToken authentication = getAuthentication(request);
        if (null != authentication) {
            SecurityContextHolder.getContext().setAuthentication(authentication);
            chain.doFilter(request, response);
        } else {
            ResponseUtil.out(response, Result.build(null, ResultCodeEnum.PERMISSION));
        }
    }

    private UsernamePasswordAuthenticationToken getAuthentication(HttpServletRequest request) {
        // token置于header里
        String token = request.getHeader("token");
        logger.info("token:" + token);
        if (!StringUtils.isEmpty(token)) {
            String useruame = JwtHelper.getUsername(token);
            logger.info("useruame:" + useruame);
            if (!StringUtils.isEmpty(useruame)) {
                return new UsernamePasswordAuthenticationToken(useruame, null, Collections.emptyList());
            }
        }

        return null;
    }
}
```



### 6.9 认证解析`token`

```java
package com.atguigu.system.config;

import com.atguigu.system.filter.TokenAuthenticationFilter;
import com.atguigu.system.filter.TokenLoginFilter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.builders.WebSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

/**
 * Spring Security 配置类
 *
 * @author 陈江林
 * @date 2022/11/21 21:33
 */
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    /**
     * 加密方式
     *
     * @return {@link PasswordEncoder}
     */
    @Bean
    public PasswordEncoder bCryptPasswordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        // 这是配置的关键，决定哪些接口开启防护，哪些接口绕过防护
        http
                // 关闭csrf
                .csrf().disable()
                // 开启跨域以便前端调用接口
                .cors().and()
                .authorizeRequests()
                // 指定某些接口不需要通过验证即可访问。登陆接口肯定是不需要认证的
                .antMatchers("/admin/system/index/login").permitAll()
                // 这里意思是其它所有接口需要认证才能访问
                .anyRequest().authenticated()
                .and()
                // TokenAuthenticationFilter放到UsernamePasswordAuthenticationFilter的前面，这样做就是为了除了登录的时候去查询数据库外，其他时候都用token进行认证。
                .addFilterBefore(new TokenAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class)
                .addFilter(new TokenLoginFilter(authenticationManager()));

        // 禁用session
        http.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);
    }

    /**
     * 配置哪些请求不拦截
     * 排除swagger相关请求
     *
     * @param web
     * @throws Exception
     */
    @Override
    public void configure(WebSecurity web) throws Exception {
        web.ignoring().antMatchers("/favicon.ico", "/swagger-resources/**", "/webjars/**", "/v2/**", "/swagger-ui.html/**", "/doc.html");
    }
}
```

- 说明：

1. 我们是前后端分离项目，使用`jwt`生成`token`，即用户状态保存在客户端中，前后端交互`api`接口，无`session`生成，所以我们不需要配置`formLogin`，`session`禁用
2. 在浏览器访问时

```json
{
    "code": 209,
    "message": "没有权限",
    "data": null
}
```

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669233057837-91f2a8d5-3e4c-4c77-8b9f-4b0f487c0fa3.png)



### 6.10 通过`swagger`测试登录

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669229775811-d941fb41-f980-4231-a78a-1d09d2b3dbc7.png)

## 7 用户授权

- 在`Spring Security`中，会使用默认的`FilterSecurityInterceptor`来进行权限校验，在`FilterSecurityInterceptor`中会从`SecurityContextHolder`获取其中的`Authentication`，然后获取其中的权限信息。判断当前用户是否拥有访问当前资源所需的权限
- `Spring Security`中的`Authentication`类

```java
public interface Authentication extends Principal, Serializable {
	//权限数据列表
    Collection<? extends GrantedAuthority> getAuthorities();

    Object getCredentials();

    Object getDetails();

    Object getPrincipal();

    boolean isAuthenticated();

    void setAuthenticated(boolean var1) throws IllegalArgumentException;
}
```

- 前面登录时执行`loadUserByUsername`方法时，`return new CustomUser(sysUser, Collections.emptyList());`后面的空数据对接就是返回给`Spring Security`的权限数据
- 在`TokenAuthenticationFilter`中怎么获取权限数据呢？登录时我们把权限数据保存到`redis`中（用户名为`key`，权限数据为`value`即可），这样通过`token`获取用户名即可拿到权限数据，这样就可构成除完整的`Authenticatoin`对象



### 7.1 修改`loadUserByUsername`接口方法

```java
package com.atguigu.system.service.impl;

import com.alibaba.fastjson.JSON;
import com.atguigu.model.system.SysUser;
import com.atguigu.system.custom.CustomUser;
import com.atguigu.system.service.SysMenuService;
import com.atguigu.system.service.SysUserService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;

import java.util.ArrayList;
import java.util.List;

/**
 * @author 陈江林
 * @date 2022/11/23 00:11
 */
@Component
@Slf4j
public class UserDetailsServiceImpl implements UserDetailsService {

    @Autowired
    private SysUserService sysUserService;

    @Autowired
    private SysMenuService sysMenuService;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        SysUser sysUser = sysUserService.getByUsername(username);
        if (null == sysUser) {
            throw new UsernameNotFoundException("用户名不存在!");
        }

        if (sysUser.getStatus() == 0) {
            throw new RuntimeException("账号已停用!");
        }

        List<String> userPermsList = sysMenuService.getUserButtonList(sysUser.getId());
        List<SimpleGrantedAuthority> authorities = new ArrayList<>();
        userPermsList.forEach(str -> {
            if (!StringUtils.isEmpty(str)) {
                authorities.add(new SimpleGrantedAuthority(str.trim()));
            }
        });

        return new CustomUser(sysUser, authorities);
    }

}
```



### 7.2 配置`redis`

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```



### 7.3 修改`TokenLoginFilter`登录成功方法

- 登录成功我们将权限数据保存到`redis`

```java
package com.atguigu.system.filter;

import com.alibaba.fastjson.JSON;
import com.atguigu.common.result.Result;
import com.atguigu.common.result.ResultCodeEnum;
import com.atguigu.common.utils.JwtHelper;
import com.atguigu.common.utils.ResponseUtil;
import com.atguigu.model.vo.LoginVo;
import com.atguigu.system.custom.CustomUser;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.security.web.util.matcher.AntPathRequestMatcher;

import javax.servlet.FilterChain;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

/**
 * @author 陈江林
 * @date 2022/11/23 00:14
 */
public class TokenLoginFilter extends UsernamePasswordAuthenticationFilter {

    private RedisTemplate redisTemplate;

    public TokenLoginFilter(AuthenticationManager authenticationManager, RedisTemplate redisTemplate) {
        this.setAuthenticationManager(authenticationManager);
        this.setPostOnly(false);
        // 指定登录接口及提交方式，可以指定任意路径
        this.setRequiresAuthenticationRequestMatcher(
                new AntPathRequestMatcher("/admin/system/index/login", "POST")
        );
        this.redisTemplate = redisTemplate;
    }

    /**
     * 登录认证
     *
     * @param req
     * @param res
     * @return
     * @throws AuthenticationException
     */
    @Override
    public Authentication attemptAuthentication(HttpServletRequest req, HttpServletResponse res)
            throws AuthenticationException {
        try {
            LoginVo loginVo = new ObjectMapper().readValue(req.getInputStream(), LoginVo.class);
            Authentication authenticationToken = new UsernamePasswordAuthenticationToken(loginVo.getUsername(), loginVo.getPassword());
            return this.getAuthenticationManager().authenticate(authenticationToken);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    /**
     * 登录成功
     *
     * @param request
     * @param response
     * @param chain
     * @param auth
     * @throws IOException
     * @throws ServletException
     */
    @Override
    protected void successfulAuthentication(HttpServletRequest request, HttpServletResponse response, FilterChain chain,
                                            Authentication auth) throws IOException, ServletException {
        // 获取认证对象
        CustomUser customUser = (CustomUser) auth.getPrincipal();
        // 保存权限数据
        redisTemplate.opsForValue().set(customUser.getUsername(),
                JSON.toJSONString(customUser.getAuthorities()));
        // 生成 token
        String token = JwtHelper.createToken(customUser.getSysUser().getId(), customUser.getSysUser().getUsername());
        // 返回
        Map<String, Object> map = new HashMap<>();
        map.put("token", token);
        ResponseUtil.out(response, Result.ok(map));
    }

    /**
     * 登录失败
     *
     * @param request
     * @param response
     * @param e
     * @throws IOException
     * @throws ServletException
     */
    @Override
    protected void unsuccessfulAuthentication(HttpServletRequest request, HttpServletResponse response,
                                              AuthenticationException e) throws IOException, ServletException {
        if (e.getCause() instanceof RuntimeException) {
            ResponseUtil.out(response, Result.build(null, 204, e.getMessage()));
        } else {
            ResponseUtil.out(response, Result.build(null, ResultCodeEnum.LOGIN_MOBLE_ERROR));
        }
    }

}
```

### 7.4 修改`TokenAuthenticationFitler`

- 认证是`redis`里面获取权限数据

```java
package com.atguigu.system.filter;

import com.alibaba.fastjson.JSON;
import com.atguigu.common.result.Result;
import com.atguigu.common.result.ResultCodeEnum;
import com.atguigu.common.utils.JwtHelper;
import com.atguigu.common.utils.ResponseUtil;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import javax.servlet.FilterChain;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.*;

/**
 * 认证解析过滤器
 *
 * @author 陈江林
 * @date 2022/11/23 00:23
 */
public class TokenAuthenticationFilter extends OncePerRequestFilter {

    private RedisTemplate redisTemplate;

    public TokenAuthenticationFilter(RedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        logger.info("uri:" + request.getRequestURI());
        // 如果是登录接口，直接放行
        if ("/admin/system/index/login".equals(request.getRequestURI())) {
            chain.doFilter(request, response);
            return;
        }

        UsernamePasswordAuthenticationToken authentication = getAuthentication(request);
        if (null != authentication) {
            SecurityContextHolder.getContext().setAuthentication(authentication);
            chain.doFilter(request, response);
        } else {
            ResponseUtil.out(response, Result.build(null, ResultCodeEnum.PERMISSION));
        }
    }

    private UsernamePasswordAuthenticationToken getAuthentication(HttpServletRequest request) {
        // token置于header里
        String token = request.getHeader("token");
        logger.info("token:" + token);
        if (!StringUtils.isEmpty(token)) {
            String username = JwtHelper.getUsername(token);
            logger.info("useruame:" + username);
            if (!StringUtils.isEmpty(username)) {
                // 权限
                String authoritiesString = Objects.requireNonNull(redisTemplate.opsForValue().get(username)).toString();
                List<Map> mapList = JSON.parseArray(authoritiesString, Map.class);
                List<SimpleGrantedAuthority> authorities = new ArrayList<>();
                mapList.forEach(map -> {
                    authorities.add(new SimpleGrantedAuthority(map.get("authority").toString()));
                });

                return new UsernamePasswordAuthenticationToken(username, null, authorities);
            }
        }

        return null;
    }
}
```



### 7.5 修改配置类

- 修改`WebSecurityConfig`类
- 配置类添加注解
- 开启基于方法的安全认证机制，也就是说在`web`层的`controller`启用注解机制的安全确认

```java
@EnableGlobalMethodSecurity(prePostEnabled = true)
```

- 添加注入`bean`

```java
@Autowired
private RedisTemplate redisTemplate;
```

- 添加参数
- 两个`filter`添加`redisTempldate`参数

```java
package com.atguigu.system.config;

import com.atguigu.system.filter.TokenAuthenticationFilter;
import com.atguigu.system.filter.TokenLoginFilter;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.builders.WebSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

/**
 * Spring Security 配置类
 * `@EnableGlobalMethodSecurity(prePostEnabled = true)`：开启注解功能，默认禁用注解
 *
 * @author 陈江林
 * @date 2022/11/21 21:33
 */
@Configuration
@EnableWebSecurity
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private RedisTemplate redisTemplate;

    /**
     * 加密方式
     *
     * @return {@link PasswordEncoder}
     */
    @Bean
    public PasswordEncoder bCryptPasswordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        // 这是配置的关键，决定哪些接口开启防护，哪些接口绕过防护
        http
                // 关闭csrf
                .csrf().disable()
                // 开启跨域以便前端调用接口
                .cors().and()
                .authorizeRequests()
                // 指定某些接口不需要通过验证即可访问。登陆接口肯定是不需要认证的
                .antMatchers("/admin/system/index/login").permitAll()
                // 这里意思是其它所有接口需要认证才能访问
                .anyRequest().authenticated()
                .and()
                // TokenAuthenticationFilter放到UsernamePasswordAuthenticationFilter的前面，这样做就是为了除了登录的时候去查询数据库外，其他时候都用token进行认证。
                .addFilterBefore(new TokenAuthenticationFilter(redisTemplate), UsernamePasswordAuthenticationFilter.class)
                .addFilter(new TokenLoginFilter(authenticationManager(), redisTemplate));

        // 禁用session
        http.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);
    }

    /**
     * 配置哪些请求不拦截
     * 排除swagger相关请求
     *
     * @param web
     * @throws Exception
     */
    @Override
    public void configure(WebSecurity web) throws Exception {
        web.ignoring().antMatchers("/favicon.ico", "/swagger-resources/**", "/webjars/**", "/v2/**", "/swagger-ui.html/**", "/doc.html");
    }
}
```

### 7.6 `service-system`模块添加`redis`配置

```yaml
spring:
  redis:
    host: 127.0.0.1
    port: 6379
    database: 0
    timeout: 1800000
    jedis:
      pool:
        max-active: 20 #最大连接数
        max-wait: -1    #最大阻塞等待时间(负数表示没限制)
        max-idle: 5    #最大空闲
        min-idle: 0     #最小空闲
```



### 7.7 控制`controller`层接口权限

- `Spring Security`默认是禁用注解的，要想开启注解，需要在继承`WebSecurityConfigurerAdaper`的类上加`@EnableGlobalMethodSecurity`注解，来判断用户对某个控制层的方法是否具有访问权限
- 通过`@PreAuthorize`标签控制`Controller`层接口权限

```java
package com.atguigu.system.controller;

import com.atguigu.common.result.Result;
import com.atguigu.model.system.SysRole;
import com.atguigu.model.vo.AssginRoleVo;
import com.atguigu.model.vo.SysRoleQueryVo;
import com.atguigu.system.service.SysRoleService;
import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.core.metadata.IPage;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;

/**
 * @author 陈江林
 * @date 2022/11/10 16:08
 */
@Api(tags = "角色管理接口")
@RestController
@RequestMapping("/admin/system/sysRole")
public class SysRoleController {

    @Autowired
    private SysRoleService sysRoleService;

    @PreAuthorize("hasAuthority('btn.sysRole.list')")
    @ApiOperation(value = "根据用户id获取对应角色")
    @GetMapping("/getRolesByUserId/{userId}")
    public Result<Map<String, Object>> getRolesByUserId(
            @PathVariable Long userId
    ) {
        return Result.ok(sysRoleService.getRolesByUserId(userId));
    }

    @PreAuthorize("hasAuthority('btn.sysRole.add')")
    @ApiOperation(value = "给用户分配角色")
    @PostMapping("/doAssign")
    public Result<List<SysRole>> doAssign(
            @RequestBody AssginRoleVo assginRoleVo
    ) {
        sysRoleService.doAssign(assginRoleVo);
        return Result.ok();
    }

    @PreAuthorize("hasAuthority('btn.sysRole.list')")
    @ApiOperation(value = "查询所有角色")
    @GetMapping("/findAll")
    public Result<List<SysRole>> findAll() {
        return Result.ok(sysRoleService.list());
    }

    @PreAuthorize("hasAuthority('btn.sysRole.remove')")
    @ApiOperation(value = "逻辑删除")
    @DeleteMapping("/remove/{id}")
    public Result removeById(
            @PathVariable Long id
    ) {
        if (sysRoleService.removeById(id)) {
            return Result.ok();
        } else {
            return Result.fail();
        }
    }

    @PreAuthorize("hasAuthority('btn.sysRole.list')")
    @ApiOperation(value = "条件分页查询")
    @GetMapping("/{page}/{limit}")
    public Result<IPage<SysRole>> findQueryRole(
            @PathVariable Long page,
            @PathVariable Long limit,
            SysRoleQueryVo sysRoleQueryVo
    ) {
        return Result.ok(sysRoleService.getPage(new Page<>(page, limit), sysRoleQueryVo));
    }

    @PreAuthorize("hasAuthority('btn.sysRole.add')")
    @ApiOperation("角色添加")
    @PostMapping("/save")
    public Result saveRole(
            @RequestBody SysRole sysRole
    ) {
        if (0 != sysRoleService.count(new LambdaQueryWrapper<SysRole>()
                .eq(SysRole::getRoleName, sysRole.getRoleName()))) {
            return Result.fail().message("角色名称已存在!");
        }

        if (0 != sysRoleService.count(new LambdaQueryWrapper<SysRole>()
                .eq(SysRole::getRoleCode, sysRole.getRoleCode()))) {
            return Result.fail().message("角色编码已存在!");
        }

        if (sysRoleService.save(sysRole)) {
            return Result.ok();
        } else {
            return Result.fail();
        }
    }

    @PreAuthorize("hasAuthority('btn.sysRole.update')")
    @ApiOperation("角色修改")
    @PutMapping("/update")
    public Result updateRole(
            @RequestBody SysRole sysRole
    ) {
        if (sysRoleService.updateById(sysRole)) {
            return Result.ok();
        } else {
            return Result.fail();
        }
    }

    @PreAuthorize("hasAuthority('btn.sysRole.list')")
    @ApiOperation("根据id查询角色")
    @GetMapping("/findRoleById/{id}")
    public Result<SysRole> findRoleById(
            @PathVariable Long id
    ) {
        return Result.ok(sysRoleService.getById(id));
    }

    @PreAuthorize("hasAuthority('btn.sysRole.remove')")
    @ApiOperation("批量删除")
    @DeleteMapping("/batchRemove")
    public Result batchRemove(
            @RequestBody List<Long> ids
    ) {
        if (sysRoleService.removeByIds(ids)) {
            return Result.ok();
        } else {
            return Result.fail();
        }
    }
}
```



### 7.8 测试服务器端权限

- 用户名：`wangqq`
- 密码：`123456`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669325339492-bc90b29d-66bd-47cf-94c9-fbc9edf42968.png)

#### 7.8.1 用户无法登录-修改规则--`validate.js`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1669326513429-afa6f0e8-a3ef-4423-b05c-161d5a7f58a0.png)



### 7.9 异常处理

- 异常处理有两种方式

1. 扩展`Spirng Security`异常处理类：`AccessDeniedHandler`、`AuthenticationEntryPoint`
2. 在`Spring Boot`全局异常统一处理

- 第一种方案说明：如果系统实现了全局异常处理，那么全局异常处理首先会获取`AccessDeniedException`异常，要想`Spring Security`扩展异常生效，必须在全局异常再次抛出该异常
- 我们使用第二种方案

```java
    /**
     * spring security 权限异常
     *
     * @param e e
     * @return {@link Result}
     */
    @ExceptionHandler(AccessDeniedException.class)
    public Result error(AccessDeniedException e) {
        e.printStackTrace();
        return Result.build(null, ResultCodeEnum.PERMISSION);
    }
    
```

- `AccessDeniedException`需要引入依赖，`Spring Security`对应的异常

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
    <scope>provided</scope>
</dependency>
```
