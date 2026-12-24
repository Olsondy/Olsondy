---
title: Java 与前端工程实践开发备忘录
description: Spring Boot、Elasticsearch、Vue、OnlyOffice 与 Redis 等日常开发排坑备忘录。
pubDate: '2023-04-12T16:00:31.050Z'
lastModDate: '2023-12-12T18:00:01.081Z'
category: tech
tags:
  - java
  - spring-boot
  - elasticsearch
  - vuejs
  - redis
---

## Spring Boot 相关

### 纠错：认识 `bootstrap.yml`

> 首先，`bootstrap.yml` 作为配置文件是在 Spring Cloud 中实现的，而不是 Spring Boot。纯 Spring Boot 并不会加载 `bootstrap.yml`。

- 在 Spring Cloud 中，`bootstrap.yml` 用于优先加载高优先级配置（不会被后续覆盖），通常用于加载配置中心连接信息。不要在这里混入普通业务属性，容易引发意料之外的解析问题（例如配置 `0000` 被解析为 `0`），按 Spring Cloud 官方建议仅放引导配置即可。

### Spring Cloud OpenFeign

- Feign 底层走 HTTP 协议，即便利用接口封装成类 RPC 调用方式，本质仍是 HTTP。实际使用中速度尚可，相比纯 RPC 在稳定性、熔断保护、链路监控和追踪方面更容易集成。
- Spring Cloud 的 HTTP 调用可从以下几方面优化：
  - 替换为 OkHttp3 客户端。
  - 避免在同步接口链路中做无保护的异步等待，异步场景优先借助消息队列和缓存。
  - HTTP/1.1 场景下合理利用 `keep-alive` 降低建连开销。
  - 按需评估开启 HTTP/2。

### Spring Boot 2.x 常用记录

- WebFlux 场景下 Spring Boot 2.x 不使用 `server.servlet.context-path`，而是使用 `spring.webflux.base-path`。
- `@ConditionalOnProperty` 注解说明：

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
@Documented
@Conditional(OnPropertyCondition.class)
public @interface ConditionalOnProperty {
  // 数组，获取对应 property 名称的值，与 name 不可同时使用
  String[] value() default {};
  // 配置属性名称的前缀，比如 spring.http.encoding
  String prefix() default "";
  // 数组，配置属性完整名称或部分名称
  // 可与 prefix 组合使用，组成完整的配置属性名称，与 value 不可同时使用
  String[] name() default {};
  // 可与 name 组合使用，比较获取到的属性值与 havingValue 给定的值是否相同，相同才加载配置
  String havingValue() default "";
  // 缺少该配置属性时是否可以加载。如果为 true，没有该配置属性时也会正常加载；反之则不会生效
  boolean matchIfMissing() default false;
}
```

### Spring Boot Data Redis 与 Data Elasticsearch 的 Netty 冲突

#### 问题场景

- `spring-data-elasticsearch` 和 `spring-boot-data-redis` 都使用 Netty 作为通信框架。若启动时优先加载 Redis 连接 Bean，后续初始化 Elasticsearch 时可能导致启动失败，抛出异常：
  `Caused by: java.lang.IllegalStateException: availableProcessors is already set to [4], rejecting [4]`
- 原因在于 Elasticsearch 的 `Netty4Utils` 会再次设置 Netty 处理器数量参数，触发 `NettyRuntime` 的重复赋值校验：

```java
package org.elasticsearch.transport.netty4;
// 省略....

public class Netty4Utils {

    private static final AtomicBoolean isAvailableProcessorsSet = new AtomicBoolean();

    /**
     * Set the number of available processors that Netty uses for sizing various resources (e.g., thread pools).
     *
     * @param availableProcessors the number of available processors
     * @throws IllegalStateException if available processors was set previously and the specified value does not match the already-set value
     */
    public static void setAvailableProcessors(final int availableProcessors) {
        // we set this to false in tests to avoid tests that randomly set processors from stepping on each other
        final boolean set = Booleans.parseBoolean(System.getProperty("es.set.netty.runtime.available.processors", "true"));
        if (set == false) {
            return;
        }

        /*
         * This can be invoked twice, once from Netty4Transport and another time from Netty4HttpServerTransport; however,
         * Netty4Runtime#availableProcessors forbids settings the number of processors twice so we prevent double invocation here.
         */
        if (isAvailableProcessorsSet.compareAndSet(false, true)) {
            NettyRuntime.setAvailableProcessors(availableProcessors);
        } else if (availableProcessors != NettyRuntime.availableProcessors()) {
            /*
             * We have previously set the available processors yet either we are trying to set it to a different value now or there is a bug
             * in Netty and our previous value did not take, bail.
             */
            final String message = String.format(
                Locale.ROOT,
                "available processors value [%d] did not match current value [%d]",
                availableProcessors,
                NettyRuntime.availableProcessors()
            );
            throw new IllegalStateException(message);
        }
    }
}
```

- 参考讨论：[为什么设置默认值](https://discuss.elastic.co/t/need-info-for-es-set-netty-runtime-available-processors/111322/2)

#### 解决方案

- GitHub [Issue #41176](https://github.com/elastic/elasticsearch/issues/41176)
- 调整加载顺序，使 ES 配置优先加载
- 或在启动类中添加系统属性覆盖配置：

```java
public static void main(String[] args) {
    System.setProperty("es.set.netty.runtime.available.processors", "false");
    SpringApplication.run(Application.class, args);
}

// 或静态代码块
static {
    System.setProperty("es.set.netty.runtime.available.processors", "false");
}
```

- 也可以在启动命令中通过 JVM 参数覆盖：`-Des.set.netty.runtime.available.processors=false`

#### 总结

> 只要项目集成了其他依赖 Netty 的框架并在 Spring Boot 自动配置阶段加载（例如 `spring-boot-starter-actuator` 中的 Elasticsearch 健康检查配置），都可能触发同类冲突。

### Spring Boot 中的 `@Order` 注解

- 当通过 `@Order` 指定集合注入顺序时，定义两个实现同一接口的 Bean：

```java
public interface IBean {
}

@Order(2)
@Component
public class AnoBean1 implements IBean {

    private String name = "ano order bean 1";

    public AnoBean1() {
        System.out.println(name);
    }
}

@Order(1)
@Component
public class AnoBean2 implements IBean {

    private String name = "ano order bean 2";

    public AnoBean2() {
        System.out.println(name);
    }
}
```

- 在测试 Bean 中注入 `List<IBean>`，验证遍历顺序：

```java
@Component
public class AnoTestBean {

    public AnoTestBean(List<IBean> anoBeanList) {
        for (IBean bean : anoBeanList) {
            System.out.println("in ano testBean: " + bean.getClass().getName());
        }
    }
}
```

- 输出结果如下，`anoBean2` 排在前面：

```text
ano order bean 1
ano order bean 2
in ano testBean:com.git.hui.boot.beanorder.order.right.ano.order.AnoBean2
in ano testBean:com.git.hui.boot.beanorder.order.right.ano.order.AnoBean1
```

- 结论：`@Order` 仅决定集合注入后的排序/使用顺序，不能决定 Bean 的初始化加载顺序。

### Spring Boot 依赖外部 JAR 的打包配置

#### 依赖配置

```xml
<dependency>
    <!-- groupId 和 artifactId 按需自定义 -->
    <groupId>com.example</groupId>
    <artifactId>third-party-api</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/../lib/third-party.jar</systemPath>
</dependency>
```

#### 打包配置

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <version>${spring-boot.version}</version>
            <configuration>
                <!-- 关键配置：将 system 作用域依赖打入可执行 JAR -->
                <includeSystemScope>true</includeSystemScope>
                <excludes>
                    <exclude>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                    </exclude>
                </excludes>
            </configuration>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### Spring Interceptor 使用注意事项

> 如非特殊场景，不建议直接在 `Interceptor` 中读取请求体（body）。建议改用 `Filter` 实现，或在 `Filter` 中使用 `HttpServletRequestWrapper` 缓存并包装请求后再向下传递给 `Interceptor`。因为在执行链 `Filter > Interceptor > Controller` 中，body 以 `InputStream` 形式传递，一旦在 `Interceptor` 中直接消费完流，后续 `Controller` 将无法读取参数并抛出 `stream is closed` 异常。

### Spring Boot Validator 校验与自定义消息文件整合

`spring-boot-starter-validation` 底层由 `hibernate-validator` 实现，默认读取 JSR-303 规范的 `ValidationMessages.properties`。若需整合自定义的 Spring `MessageSource` 文件，可手动配置 `LocalValidatorFactoryBean`。

> 官方说明：指定用于解析验证消息的自定义 Spring `MessageSource`，而不依赖类路径下 JSR-303 默认的 `ValidationMessages.properties`。

#### 加载自定义消息配置文件

```java
/**
 * Specify a custom Spring MessageSource for resolving validation messages,
 * instead of relying on JSR-303's default "ValidationMessages.properties" bundle
 * in the classpath. This may refer to a Spring context's shared "messageSource" bean.
 */
@Bean
public LocalValidatorFactoryBean localValidatorFactoryBean() {
    LocalValidatorFactoryBean localValidatorFactoryBean = new LocalValidatorFactoryBean();
    ReloadableResourceBundleMessageSource messageSource = new ReloadableResourceBundleMessageSource();
    messageSource.setBasename("classpath:message"); // 加载自定义 message.properties 文件
    localValidatorFactoryBean.setValidationMessageSource(messageSource);
    return localValidatorFactoryBean;
}
```

> **问题**：`LocalValidatorFactoryBean` 设置自定义 `messageSource` 不生效，原因通常是项目中有配置类继承了 `WebMvcConfigurationSupport`，导致 `Validator` 被其中的 `OptionalValidatorFactoryBean` 覆盖而丢失 `messageSource`。
> **解决**：将继承 `WebMvcConfigurationSupport` 改为实现 `WebMvcConfigurer` 接口即可。

**聚合工程多模块 message 文件处理**

- 重写 `MessageSource`，使用 `ReloadableResourceBundleMessageSource` 扫描多个模块的 `message*.properties`：

```java
@Bean
public MessageSource messageSource() throws Exception {
    ReloadableResourceBundleMessageSource reloadableResourceBundleMessageSource =
            new ReloadableResourceBundleMessageSource();
    reloadableResourceBundleMessageSource.setDefaultEncoding("UTF-8");
    PathMatchingResourcePatternResolver resourcePatternResolver = new PathMatchingResourcePatternResolver();
    Resource[] resources = resourcePatternResolver.getResources("classpath*:message*");
    if (resources.length > 0) {
        Set<String> urlSet = Arrays.stream(resources).map(resource -> {
            try {
                return resource.getURL().toString().replace(".properties", "");
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        }).collect(Collectors.toSet());
        if (CollectionUtil.isNotEmpty(urlSet)) {
            reloadableResourceBundleMessageSource.setBasenames(urlSet.toArray(new String[0]));
        } else {
            reloadableResourceBundleMessageSource.setBasename("messages");
        }
    }
    return reloadableResourceBundleMessageSource;
}
```

- 也可以不重写 Bean，直接在 YAML 中声明多个 basename：

```yaml
spring:
  messages:
    basename: message,message_shared
    encoding: UTF-8
```

**声明校验错误提示信息配置**

- 在 `message.properties` 中定义提示模板：

```properties
# message.properties
name.length.validation=名称长度只允许在{min} ~ {max}之间
```

- 在实体类字段上使用校验注解：

```java
@Length(min = 8, max = 100, message = "{name.length.validation}")
private String name;
```

- 配合 `MessageSource` 动态传入占位符参数：

```properties
# message.properties
name.length.validation={0} 名称长度只允许在{min} ~ {max}之间
```

**全局异常处理与方法级校验**

- 在全局异常处理器中捕获并格式化错误消息：

```java
@Autowired
private MessageSource messageSource;

/**
 * 处理调用接口 validator 失败抛出的异常
 */
@ExceptionHandler(BindException.class)
public ResponseResult<Void> bindExceptionHandler(MethodArgumentNotValidException argumentNotValidException) {
    List<FieldError> fieldErrors = argumentNotValidException.getBindingResult().getFieldErrors();
    List<String> collect = fieldErrors.stream()
            // 如果不使用 messageSource 进行参数处理，可直接返回 fieldError.getDefaultMessage()
            .map(fieldError -> getMessage(
                    fieldError.getDefaultMessage(),
                    new Object[]{fieldError.getField()},
                    fieldError.getDefaultMessage(),
                    LocaleContextHolder.getLocale()))
            .collect(Collectors.toList());
    return ResponseResult.error(String.valueOf(HttpStatus.BAD_REQUEST.value()), "数据验证失败，不合法的参数格式，请核对！", collect);
}

public String getMessage(String code, Object[] args, String defaultMessage, Locale locale) {
    return messageSource.getMessage(code, args, defaultMessage, locale);
}
```

- 若开启方法级参数校验，需要为 `MethodValidationPostProcessor` 指定自定义校验器：

```java
/**
 * 设置方法验证后处理器的校验器
 */
@Bean
public MethodValidationPostProcessor methodValidationPostProcessor() {
    MethodValidationPostProcessor methodValidationPostProcessor = new MethodValidationPostProcessor();
    methodValidationPostProcessor.setValidator(localValidatorFactoryBean());
    return methodValidationPostProcessor;
}
```

- 接口方法注解示例：

```java
@Validated
public class User {
    void mergeUser(
            @NotBlank(message = "{name.isNotBlank}")
            @Length(max = 10, message = "{name.length.validation}") String name) {
    }
}
```

### Spring Boot 使用 `@RequestPart`

#### 场景

接口需要通过 `multipart/form-data` 同时提交文件与 JSON 对象参数。

#### 示例

- 前端参数封装示例（Vue / Axios）：

```javascript
const studentVo = {}
const formData = new FormData()
formData.append('file', file)
formData.append(
  'studentVO',
  new Blob([JSON.stringify(studentVo)], { type: 'application/json' }),
)
axios
  .post('/upload', formData, { headers: { 'Content-Type': 'multipart/form-data' } })
  .then((response) => {
    // handle response
  })
  .catch(() => {})
```

- 后端接口示例：

```java
@PostMapping(value = "/upload")
public String uploadStuInfo(
        @RequestPart("file") MultipartFile multipartFile,
        @RequestPart StudentVO studentVO) {
    return "ok";
}
```

#### 总结

> 当后端 `@RequestPart` 接收对象参数时，前端必须将该字段封装为 `application/json` 类型的 `Blob`，否则会报 `org.springframework.web.HttpMediaTypeNotSupportedException: Content type 'application/octet-stream' not supported`。

### Spring Boot 内置 Tomcat 设置

```java
@Bean
public TomcatServletWebServerFactory servletContainer() {
    TomcatServletWebServerFactory factory = new TomcatServletWebServerFactory();
    factory.addContextCustomizers(context -> {
        SecurityConstraint securityConstraint = new SecurityConstraint();
        securityConstraint.setUserConstraint("CONFIDENTIAL");
        SecurityCollection collection = new SecurityCollection();
        collection.addPattern("/*");
        collection.addMethod("HEAD");
        collection.addMethod("PUT");
        collection.addMethod("PATCH");
        collection.addMethod("DELETE");
        collection.addMethod("TRACE");
        collection.addMethod("COPY");
        collection.addMethod("SEARCH");
        collection.addMethod("PROPFIND");
        securityConstraint.addCollection(collection);
        context.addConstraint(securityConstraint);
    });
    // 优化参数
    factory.addConnectorCustomizers(connector -> {
        connector.setAllowTrace(true);
        connector.setPort(8083);
        connector.setProperty("connectionTimeout", "30000");
        // CPU 核数
        connector.setProperty("acceptorThreadCount", "4");
        connector.setProperty("minSpareThreads", "50");
        connector.setProperty("maxSpareThreads", "50");
        connector.setProperty("maxThreads", "1000");
        connector.setProperty("maxConnections", "10000");
        connector.setProperty("protocol", "org.apache.coyote.http11.Http11Nio2Protocol");
        connector.setProperty("redirectPort", "443");
        connector.setProperty("compression", "on");
    });
    return factory;
}
```

### Ali QLExpress 使用步骤要点

- 初始化执行引擎
- 转换并编译表达式
- 注入上下文执行

### Java `Timer` vs `ExecutorService`

Q: I have code where I schedule a task using `java.util.Timer`. I was looking around and saw `ExecutorService` can do the same. What is the benefit of using one over another?

A:

> According to [Java Concurrency in Practice](http://jcip.net/):

- `Timer` can be sensitive to changes in the system clock; `ScheduledThreadPoolExecutor` isn't.
- `Timer` has only one execution thread, so a long-running task can delay other tasks. `ScheduledThreadPoolExecutor` can be configured with any number of threads and allows full control via `ThreadFactory`.
- Runtime exceptions thrown in `TimerTask` kill that single thread, making `Timer` dead. `ScheduledThreadPoolExecutor` catches runtime exceptions and lets you handle them via `afterExecute`, canceling only the failing task while others continue to run.

Prefer `ScheduledThreadPoolExecutor` over `Timer` whenever possible.

### MapStruct 插件使用记录

- 在 IntelliJ IDEA 中安装 `MapStruct Support` 插件，编写 `expression` 时提示更友好。
- 不同类型字段可通过 `@Mapping` 的 `expression` 写 Java 表达式转换，若表达式依赖外部类，可通过 `@Mapper(imports = { Arrays.class })` 导入：

```java
@Mapper
public interface MergeRuleConfigConvert extends BaseConvert<RuleConfigMergeVO, RuleConfigPO> {
    @Mapping(expression = "java(String.join(\",\", mergeVO.getRuleParamIds()))", target = "ruleParamId")
    RuleConfigPO toModel(RuleConfigMergeVO mergeVO);
}
public static final RuleConfigPO.MergeRuleConfigConvert CONFIG_MERGE_CONVERT = Mappers.getMapper(MergeRuleConfigConvert.class);
```

- 配合 Lombok 的 `@SuperBuilder` 继承父类属性时，若手动配置了 `@Mapping` 并用到父类属性，需要添加 `@Mapper(builder = @org.mapstruct.Builder(disableBuilder = true))`，避免生成的实现类编译成父类而报错：

```java
@Mapper(builder = @org.mapstruct.Builder(disableBuilder = true), imports = {Arrays.class})
public interface RuleConfigResConvert extends BaseConvert<RuleConfigResVO, RuleConfigPO> {
    @Mapping(expression = "java(Arrays.asList(ruleConfigPO.getRuleParamId().split(\",\")))", target = "ruleParamIds")
    RuleConfigResVO fromModel(RuleConfigPO ruleConfigPO);
}
public static final RuleConfigPO.RuleConfigResConvert CONFIG_RES_CONVERT = Mappers.getMapper(RuleConfigResConvert.class);
```

### Spring Boot 启动脚本与配置文件加载优先级

- 未显式指定配置文件时，JAR 同级目录或 `config/` 目录下的外部配置文件优先级高于包内 `classes` 下的配置。

```bash
# 启动时指定外部配置文件
nohup java -Xms2048M -Xmx2048M -XX:MaxPermSize=512M -jar ./app.jar --spring.config.location=./application.yml > /dev/null 2>&1 &

# 启动时指定 profile 环境
nohup java -Xms2048M -Xmx2048M -XX:MaxPermSize=512M -jar ./app.jar --spring.profiles.active=dev > /dev/null 2>&1 &
```

### Hutool Excel 工具注意

> 大文件读取性能较慢，且在部分操作系统环境下存在内存占用与泄漏风险，大数据量场景推荐使用 EasyExcel。

## Elasticsearch 相关

### ES 跨集群搜索设置

- `elasticsearch.yml` 相关配置：

```yaml
http.host: 0.0.0.0
http.port: 9200
node.name: node-1
cluster.initial_master_nodes: ["node-1"]
cluster.name: cluster_name
network.host: 0.0.0.0
network.publish_host: 127.0.0.1 # 一定要配置
http.cors.enabled: true

xpack.ml.enabled: false
xpack.security.enabled: false
```

- `kibana.yml` 配置：

```yaml
server.host: "0.0.0.0"
server.shutdownTimeout: "5s"
# macOS 容器启动的 Kibana 可通过宿主机域名访问 ES
elasticsearch.hosts: ["http://docker.for.mac.host.internal:9201"]
monitoring.ui.container.elasticsearch.enabled: true
i18n.locale: "zh-CN"
```

- 设置远程集群搜索：

```http
PUT _cluster/settings
{
  "persistent": {
    "cluster": {
      "remote": {
        "cluster_one": {
          "seeds": [
            "<cluster-one-ip>:9300"
          ]
        },
        "cluster_two": {
          "seeds": [
            "<cluster-two-ip>:9301"
          ]
        },
        "cluster_three": {
          "seeds": [
            "<cluster-three-ip>:9302"
          ]
        }
      }
    }
  }
}

GET _cluster/health

GET _remote/info

GET remote_cluster:sample_index/_search
```

### 组合查询示例

例如实现 `condition1 OR (condition2 AND condition3)`：

```http
POST _search
{
  "from": 0,
  "size": 20,
  "sort": {},
  "query": {
    "bool": {
      "should": [
        {
          "term": {
            "condition1": 0
          }
        },
        {
          "bool": {
            "must": [
              {
                "term": {
                  "condition2": 1
                }
              },
              {
                "wildcard": {
                  "condition3": {
                    "wildcard": "*<target-id>*"
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

## Vue 相关

### Vue CLI 4 构建优化（`vue.config.js`）

```javascript
chainWebpack: (config) => {
  config.module
    .rule('svg')
    .exclude.add(path.join(__dirname, 'src/assets/icon'))
    .end()
  config.module
    .rule('icons')
    .test(/\.svg$/)
    .include.add(path.join(__dirname, 'src/assets/icon'))
    .end()
    .use('svg-sprite-loader')
    .loader('svg-sprite-loader')
    .options({ symbolId: 'icon-[name]' })
    .end()
  config.module
    .rule('image')
    .test(/\.(png|jpe?g|gif)(\?.*)?$/)
    .use('image-webpack-loader')
    .loader('image-webpack-loader')
    .options({
      // 开发环境下关闭压缩，提升调试构建速度
      disable: process.env.NODE_ENV === 'development',
    })
    .end()

  config.when(process.env.VUE_BUILD_CONF === 'prod', (config) => {
    config.plugin('CompressionPlugin').use('compression-webpack-plugin', [
      {
        filename: '[path][base].gz',
        algorithm: 'gzip',
        test: /\.(js|css|json|txt|ico|svg)(\?.*)?$/i,
        threshold: 10240,
        minRatio: 0.8,
      },
    ])
    config
      .plugin('ScriptExtHtmlWebpackPlugin')
      .after('html')
      .use('script-ext-html-webpack-plugin', [
        {
          inline: /runtime\..*\.js$/,
        },
      ])
      .end()

    config.optimization.splitChunks({
      chunks: 'all',
      cacheGroups: {
        libs: {
          name: 'chunk-libs',
          test: /[\\/]node_modules[\\/]/,
          priority: 10,
          chunks: 'initial',
        },
        elementUI: {
          name: 'chunk-elementUI',
          priority: 20,
          test: /[\\/]node_modules[\\/]_?element-ui(.*)/,
        },
        commons: {
          name: 'chunk-commons',
          test: resolve('src/components'),
          minChunks: 3,
          priority: 5,
          reuseExistingChunk: true,
        },
      },
    })
    config.optimization.runtimeChunk('single')
    // 移除 debugger 与 console
    config.optimization.minimizer('terser').tap((args) => {
      args[0].terserOptions.compress.drop_console = true
      args[0].terserOptions.compress.drop_debugger = true
      args[0].terserOptions.compress.pure_funcs = ['console.log']
      args[0].terserOptions.output = {
        comments: false,
      }
      return args
    })
  })
}
```

## Docker 部署与集成 OnlyOffice

### 安装要点

- 如需启用 `example` 示例页面，需在 `/etc/onlyoffice/documentserver-example/default.json` 中将 `example` 地址配置为 Docker 网卡可达地址。

### JWT 鉴权访问

- OnlyOffice 7.2+ 默认开启 JWT 认证，服务启动后会生成签名密钥，可在 `/etc/onlyoffice/documentserver/local.json` 中查看。前端初始化编辑器时需携带由后端签名生成的 `token`，配置示例：

```json
{
  "document": {
    "info": {
      "owner": "Me",
      "favorite": null,
      "uploaded": "Wed Sep 13 2023"
    },
    "permissions": {
      "comment": true,
      "copy": true,
      "download": true,
      "edit": true,
      "print": true,
      "fillForms": true,
      "modifyFilter": true,
      "modifyContentControl": true,
      "review": true,
      "chat": true,
      "commentGroups": {},
      "protect": true
    },
    "fileType": "docx",
    "key": "1671695205",
    "urlUser": "http://localhost:4000/download?fileName=new.docx&userAddress=<user-address>",
    "title": "new.docx",
    "url": "http://localhost:4000/download?fileName=new.docx&userAddress=<user-address>",
    "directUrl": "",
    "referenceData": {
      "instanceId": "http://localhost:4000",
      "fileKey": "{\"userAddress\":\"127.0.0.1\",\"fileName\":\"new.docx\"}"
    }
  },
  "documentType": "word",
  "editorConfig": {
    "actionLink": null,
    "callbackUrl": "http://localhost:4000/track?fileName=new.docx&userAddress=<user-address>",
    "coEditing": null,
    "createUrl": "http://localhost:4000/create?fileExt=docx&sample=false",
    "customization": {
      "logo": {
        "image": "",
        "imageEmbedded": "",
        "url": "https://www.onlyoffice.com"
      },
      "goback": {
        "url": "http://localhost:4000/"
      },
      "autosave": true,
      "comments": true,
      "compactHeader": false,
      "compactToolbar": false,
      "compatibleFeatures": false,
      "forcesave": false,
      "help": true,
      "hideRightMenu": false,
      "hideRulers": false,
      "submitForm": false,
      "about": true,
      "feedback": true
    },
    "embedded": {
      "embedUrl": null,
      "saveUrl": null,
      "shareUrl": null,
      "toolbarDocked": null
    },
    "lang": "en",
    "mode": "edit",
    "user": {
      "id": "1",
      "name": "John Smith",
      "group": ""
    },
    "templates": [
      {
        "image": "",
        "title": "Blank",
        "url": "http://localhost:4000/create?fileExt=docx&sample=false"
      },
      {
        "image": "http://localhost:4000/css/img/file_docx.svg",
        "title": "With sample content",
        "url": "http://localhost:4000/create?fileExt=docx&sample=true"
      }
    ]
  },
  "token": "<your-jwt-token>",
  "type": "desktop",
  "width": "100%",
  "height": "100%",
  "events": {}
}
```

- 请求流程：后端组装文档配置并使用 OnlyOffice 的 JWT secret 签名生成 `token` 一并返回，前端携带 `token` 与文件地址调用 OnlyOffice API 完成预览或编辑。

### 常见问题

- 官方 Spring 示例创建文件后无法打开页面：Chrome 默认阻止非 HTTPS 页面的不安全重定向，可在 `chrome://settings/content` 中将目标站点设为允许不安全内容。
- 打开文件提示下载失败：多为 DocumentServer 容器无法访问后端提供的文件下载地址，检查 `document.url` / `editorConfig.callbackUrl` 对应的 IP 和端口是否对容器网络可达。

## Spring Boot 批量获取 Redis Key 超时问题

`SCAN` 相比 `KEYS` 更加安全高效，可避免一次性遍历海量 Key 导致 Redis 主线程阻塞与客户端超时：

```java
// 实例化 RedisTemplate（按实际场景注入）
RedisTemplate<String, String> redisTemplate = new RedisTemplate<>();
redisTemplate.setConnectionFactory(connectionFactory);
redisTemplate.afterPropertiesSet();

// 构造 ScanOptions
ScanOptions options = ScanOptions.scanOptions().match("prefix:*").count(1000).build();

// 获取 ScanCursor
ScanCursor<String> cursor = (ScanCursor<String>) redisTemplate.executeWithStickyConnection((RedisCallback) redisConnection -> {
    Cursor<byte[]> cursor1 = redisConnection.scan(options);
    return new ScanCursorWrapper(cursor1);
});

// 遍历 ScanCursor（注意可能出现重复 Key，需做去重处理）
while (cursor.hasNext()) {
    String key = cursor.next();
    // 对 key 进行操作
}

public static Set<String> getKeysByPattern(String keyPattern) {
    log.info(">>>>>>>>> clean keys");
    return redisTemplate.execute((RedisCallback<Set<String>>) connection -> {
        Set<String> keys = new HashSet<>();
        try (Cursor<byte[]> cursor = connection.scan(
                ScanOptions.scanOptions().match(keyPattern + "*").count(10000).build())) {
            while (cursor.hasNext()) {
                keys.add(new String(cursor.next()));
            }
        }
        return keys;
    });
}
```

需要注意 `SCAN` 基于游标迭代，遍历期间若发生键空间扩容或新增 Key，可能存在重复或遗漏，业务上需做好去重与幂等处理。

## Maven Wrapper 国内镜像配置

```properties
distributionUrl=https://mirrors.huaweicloud.com/repository/maven/org/apache/maven/apache-maven/3.6.3/apache-maven-3.6.3-bin.zip
wrapperUrl=https://mirrors.huaweicloud.com/repository/maven/io/takari/maven-wrapper/0.5.6/maven-wrapper-0.5.6.jar
```
