# 1. Sharding JDBC

## 目录
- [1. Sharding JDBC](#1-sharding-jdbc)
  - [1.1 Sharding JDBC定位](#11-sharding-jdbc定位)
  - [1.2 项目依赖与环境准备](#12-项目依赖与环境准备)
  - [1.3 数据源配置](#13-数据源配置)
  - [1.4 实体类与Mapper](#14-实体类与mapper)
  - [1.5 分库策略配置](#15-分库策略配置)
  - [1.6 分库插入测试](#16-分库插入测试)
  - [1.7 分表概念与建表](#17-分表概念与建表)
  - [1.8 分表策略配置](#18-分表策略配置)
  - [1.9 分表插入与查询测试](#19-分表插入与查询测试)
  - [1.10 范围查询处理](#110-范围查询处理)

---


## 1.1 Sharding JDBC定位

![image-20220414214856875](https://s2.loli.net/2023/03/07/HTlcExgCfZvG9MP.jpg)

**官方文档（中文）：** https://shardingsphere.apache.org/document/5.1.0/cn/overview/#shardingsphere-jdbc

定位为轻量级 Java 框架，在 Java 的 JDBC 层提供的额外服务，它使用客户端直连数据库，以 jar 包形式提供服务，无需额外部署和依赖，可理解为增强版的 JDBC 驱动，完全兼容 JDBC 和各种 ORM 框架。

- 适用于任何基于 JDBC 的 ORM 框架，如：JPA, Hibernate, Mybatis, Spring JDBC Template 或直接使用 JDBC；
- 支持任何第三方的数据库连接池，如：DBCP, C3P0, BoneCP, HikariCP 等；
- 支持任意实现 JDBC 规范的数据库，目前支持 MySQL，PostgreSQL，Oracle，SQLServer 以及任何可使用 JDBC 访问的数据库。

## 1.2 项目依赖与环境准备

这里我们主要演示一下水平分表方式，我们直接创建一个新的SpringBoot项目即可，依赖如下：

```xml
<dependencies>
  	<!--  ShardingJDBC依赖，那必须安排最新版啊，希望你们看视频的时候还是5.X版本  -->
    <dependency>
        <groupId>org.apache.shardingsphere</groupId>
        <artifactId>shardingsphere-jdbc-core-spring-boot-starter</artifactId>
        <version>5.1.0</version>
    </dependency>
  
    <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>2.2.2</version>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

数据库我们这里直接用上节课的即可，因为只需要两个表结构一样的数据库即可，正好上节课进行了同步，所以我们直接把从库变回正常状态就可以了：

```sql
stop replica;
```

接着我们把两个表的root用户密码改一下，一会用这个用户连接数据库：

```sql
update user set authentication_string='' where user='root';
update user set host = '%' where user = 'root';
alter user root identified with mysql_native_password by '123456';
FLUSH PRIVILEGES;
```

接着我们来看，如果直接尝试开启服务器，那肯定是开不了的，因为我们要配置数据源：

![image-20220414212443482](https://s2.loli.net/2023/03/07/GEfPLSIZyobhtTe.jpg)

## 1.3 数据源配置

那么数据源该怎么配置呢？现在我们是一个分库分表的状态，需要配置两个数据源：

```yaml
spring:
  shardingsphere:
    datasource:
      # 有几个数据就配几个，这里是名称，按照下面的格式，名称+数字的形式
      names: db0,db1
      # 为每个数据源单独进行配置
      db0:
      	# 数据源实现类，这里使用默认的HikariDataSource
        type: com.zaxxer.hikari.HikariDataSource
        # 数据库驱动
        driver-class-name: com.mysql.cj.jdbc.Driver
        # 不用我多说了吧
        jdbc-url: jdbc:mysql://192.168.0.8:3306/yyds
        username: root
        password: 123456
      db1:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://192.168.0.13:3306/yyds
        username: root
        password: 123456
```

如果启动没有问题，那么就是配置成功了：

![image-20220414222958901](https://s2.loli.net/2023/03/07/Hvm82dfbEtwBqrA.jpg)

## 1.4 实体类与Mapper

接着我们需要对项目进行一些编写，添加我们的用户实体类和Mapper：

```java
@Data
@AllArgsConstructor
public class User {
    int id;
    String name;
    String passwd;
}
```

```java
@Mapper
public interface UserMapper {

    @Select("select * from test where id = #{id}")
    User getUserById(int id);

    @Insert("insert into test(id, name, passwd) values(#{id}, #{name}, #{passwd})")
    int addUser(User user);
}
```

实际上这些操作都是常规操作，在编写代码时关注点依然放在业务本身上，现在我们就来编写配置文件，我们需要告诉ShardingJDBC要如何进行分片，首先明确：现在是两个数据库都有test表存放用户数据，我们目标是将用户信息分别存放到这两个数据库的表中。

## 1.5 分库策略配置

不废话了，直接上配置：

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        tables:
        	#这里填写表名称，程序中对这张表的所有操作，都会采用下面的路由方案
        	#比如我们上面Mybatis就是对test表进行操作，所以会走下面的路由方案
          test:
          	#这里填写实际的路由节点，比如现在我们要分两个库，那么就可以把两个库都写上，以及对应的表
          	#也可以使用表达式，比如下面的可以简写为 db$->{0..1}.test
            actual-data-nodes: db0.test,db1.test
            #这里是分库策略配置
            database-strategy:
            	#这里选择标准策略，也可以配置复杂策略，基于多个键进行分片
              standard:
              	#参与分片运算的字段，下面的算法会根据这里提供的字段进行运算
                sharding-column: id
                #这里填写我们下面自定义的算法名称
                sharding-algorithm-name: my-alg
        sharding-algorithms:
        	#自定义一个新的算法，名称随意
          my-alg:
          	#算法类型，官方内置了很多种，这里演示最简单的一种
            type: MOD
            props:
              sharding-count: 2
    props:
    	#开启日志，一会方便我们观察
			sql-show: true
```

其中，分片算法有很多内置的，可以在这里查询：https://shardingsphere.apache.org/document/5.1.0/cn/user-manual/shardingsphere-jdbc/builtin-algorithm/sharding/，这里我们使用的是MOD，也就是取模分片算法，它会根据主键的值进行取模运算，比如我们这里填写的是2，那么就表示对主键进行模2运算，根据数据源的名称，比如db0就是取模后为0，db1就是取模后为1（官方文档描述的并不是很清楚），也就是说，最终实现的效果就是单数放在`db1`，双数放在`db0`，当然它还支持一些其他的算法，这里就不多介绍了。

## 1.6 分库插入测试

那么现在我们编写一个测试用例来看看，是否能够按照我们上面的规则进行路由：

```java
@SpringBootTest
class ShardingJdbcTestApplicationTests {

    @Resource
    UserMapper mapper;

    @Test
    void contextLoads() {
        for (int i = 0; i < 10; i++) {
            //这里ID自动生成1-10，然后插入数据库
            mapper.addUser(new User(i, "xxx", "ccc"));   
        }
    }

}
```

现在我们可以开始运行了：

![image-20220415104401263](https://s2.loli.net/2023/03/07/7oBrFRwiXQxcumz.jpg)

测试通过，我们来看看数据库里面是不是按照我们的规则进行数据插入的：

![image-20220415104449502](https://s2.loli.net/2023/03/07/kZINi9wmnte3J7g.jpg)

可以看到这两张表，都成功按照我们指定的路由规则进行插入了，我们来看看详细的路由情况，通过控制台输出的SQL就可以看到：

![image-20220415105325917](https://img-blog.csdnimg.cn/img_convert/2e9cd91031d3fc7d2f11a2f59d8841ae.png)

可以看到所有的SQL语句都有一个Logic SQL（这个就是我们在Mybatis里面写的，是什么就是什么）紧接着下面就是Actual SQL，也就是说每个逻辑SQL最终会根据我们的策略转换为实际SQL，比如第一条数据，它的id是0，那么实际转换出来的SQL会在db0这个数据源进行插入。

这样我们就很轻松地实现了分库策略。

## 1.7 分表概念与建表

分库完成之后，接着我们来看分表，比如现在我们的数据库中有`test_0`和`test_1`两张表，表结构一样，但是我们也是希望能够根据id取模运算的结果分别放到这两个不同的表中，实现思路其实是差不多的，这里首先需要介绍一下两种表概念：

* **逻辑表：** 相同结构的水平拆分数据库（表）的逻辑名称，是 SQL 中表的逻辑标识。 例：订单数据根据主键尾数拆分为 10 张表，分别是 `t_order_0` 到 `t_order_9`，他们的逻辑表名为 `t_order`
* **真实表：** 在水平拆分的数据库中真实存在的物理表。 即上个示例中的 `t_order_0` 到 `t_order_9`

现在我们就以一号数据库为例，那么我们在里面创建上面提到的两张表，之前的那个`test`表删不删都可以，就当做不存在就行了：

```sql
create table test_0  (
  `id` int primary key,
  `name` varchar(255) NULL,
  `passwd` varchar(255) NULL
);

create table test_1  (
  `id` int primary key,
  `name` varchar(255) NULL,
  `passwd` varchar(255) NULL
);
```

![image-20220415110322981](https://s2.loli.net/2023/03/07/InHsNXA3E8dQBPa.jpg)

## 1.8 分表策略配置

接着我们不要去修改任何的业务代码，Mybatis里面写的是什么依然保持原样，即使我们的表名已经变了，我们需要做的是通过路由来修改原有的SQL，配置如下：

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        tables:
          test:
            actual-data-nodes: db0.test_$->{0..1}
            #现在我们来配置一下分表策略，注意这里是table-strategy上面是database-strategy
            table-strategy:
            	#基本都跟之前是一样的
              standard:
                sharding-column: id
                sharding-algorithm-name: my-alg
        sharding-algorithms:
          my-alg:
          	#这里我们演示一下INLINE方式，我们可以自行编写表达式来决定
            type: INLINE
            props:
            	#比如我们还是希望进行模2计算得到数据该去的表
            	#只需要给一个最终的表名称就行了test_，后面的数字是表达式取模算出的
            	#实际上这样写和MOD模式一模一样
              algorithm-expression: test_$->{id % 2}
              #没错，查询也会根据分片策略来进行，但是如果我们使用的是范围查询，那么依然会进行全量查询
              #这个我们后面紧接着会讲，这里先写上吧
              allow-range-query-with-inline-sharding: false
```

## 1.9 分表插入与查询测试

现在我们来测试一下，看看会不会按照我们的策略进行分表插入：

![image-20220415112809843](https://s2.loli.net/2023/03/07/OaRCMTJ1lnIicSd.jpg)

可以看到，根据我们的算法，原本的逻辑表被修改为了最终进行分表计算后的结果，我们来查看一下数据库：

![image-20220415112908760](https://s2.loli.net/2023/03/07/lfvgOjanPZHMNdr.jpg)

插入我们了解完毕了，我们来看看查询呢：

```java
@SpringBootTest
class ShardingJdbcTestApplicationTests {

    @Resource
    UserMapper mapper;

    @Test
    void contextLoads() {
        System.out.println(mapper.getUserById(0));
        System.out.println(mapper.getUserById(1));
    }

}
```

![image-20220415113139917](https://s2.loli.net/2023/03/07/7K1WBk3s8HuMeOI.jpg)

可以看到，根据我们配置的策略，查询也会自动选择对应的表进行，是不是感觉有内味了。

## 1.10 范围查询处理

那么如果是范围查询呢？

```java
@Select("select * from test where id between #{start} and #{end}")
List<User> getUsersByIdRange(int start, int end);
```

```java
@SpringBootTest
class ShardingJdbcTestApplicationTests {

    @Resource
    UserMapper mapper;

    @Test
    void contextLoads() {
        System.out.println(mapper.getUsersByIdRange(3, 5));
    }

}
```

我们来看看执行结果会怎么样：

![image-20220415113530971](https://s2.loli.net/2023/03/07/3Hj7s4xqEwiFXJB.jpg)

可以看到INLINE算法默认是不支持进行全量查询的，我们得将上面的配置项改成true：

```yaml
allow-range-query-with-inline-sharding: true
```

再次进行测试：

![image-20220415113652038](https://s2.loli.net/2023/03/07/WoQqNLCXJslBT3D.jpg)

可以看到，最终出来的SQL语句是直接对两个表都进行查询，然后求出一个并集出来作为最后的结果。

当然除了分片之外，还有广播表和绑定表机制，用于多种业务场景下，这里就不多做介绍了，详细请查阅官方文档。

