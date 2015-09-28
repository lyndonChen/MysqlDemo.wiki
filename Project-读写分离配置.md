读写分离配置：
### 通过mysql驱动类实现读写分离配置
通过MYSQL 驱动包提供的ReplicationDriver驱动实现读写分离配置，
```java
<!--
			使用mysql驱动提供读写分离驱动实现，需要根据事务特性判断读写操作。问题：如果有一个数据库宕机，不会立即切换连接 -->

		<property name="driverClassName">
			<value>com.mysql.jdbc.ReplicationDriver</value>
		</property>
		<property name="url">
			<value>jdbc:mysql:replication://master,slave,slave/hi_db?useUnicode=true&amp;characterEncoding=UTF-8&amp;zeroDateTimeBehavior=convertToNull</value>
		</property>
```
此种方式需要通过事务控制数据库操作是读操作合适写操作，设置实现读写分离，通过spring实现的配置如下：
```java
<!-- transaction configuration-->
	<bean id="transactionManager"
		  class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
		<property name="dataSource" ref="dataSource" />
	</bean>

	<!-- 定义事务通知 -->
	<tx:advice id="txAdvice" transaction-manager="transactionManager">
		<!-- 定义方法的过滤规则 -->
		<tx:attributes>
			<!-- 所有方法都使用事务 -->
			<tx:method name="*" propagation="REQUIRED"/>
			<!-- 定义所有list开头的方法都是只读的 -->
			<tx:method name="list*" read-only="true"/>
		</tx:attributes>
	</tx:advice>

	<!-- 定义AOP配置 -->
	<aop:config>
		<!-- 定义一个切入点 -->
		<aop:pointcut expression="execution (* com.camelot.demo.service..*(..))" id="services"/>
		<!-- 对切入点和事务的通知，进行适配 -->
		<aop:advisor advice-ref="txAdvice" pointcut-ref="services"/>
	</aop:config>
```
###通过使用数据库中间层实现读写分离配置
1、Mysql-proxy 
mysql官方中间件
**特点：**
可以实现负载均衡、读写分离、failover
**缺点：**
不支持大数据量的分库、分表且性能差
2、Qihoo 360 Atlas:
Atlas是由 Qihoo 360,  Web平台部基础架构团队开发维护的一个基于MySQL协议的数据中间层项目。它在MySQL官方推出的MySQL-Proxy 0.8.2版本的基础上，修改了大量bug，添加了很多功能特性。目前该项目在360公司内部得到了广泛应用，很多MySQL业务已经接入了Atlas平台，每天承载的读写请求数达几十亿条。

主要功能：
* 读写分离
* 从库负载均衡
* IP过滤
* SQL语句黑白名单
* 自动分表
**特点:**
基于mysql-proxy 0.8.2版本进行了优化，现用于360内部，每天承载读写请求数几十亿，支持负载均衡读写分离和failover，支持分表(仅限于同一台机器的同一个数据库中)，适合做读写分离
**缺点：**
1、不能实现分布式分表、所有子表都必须在同一台机器的同一个数据库里，且子表必须先建好;
2、子查询在Sharding中可能会返回不正确的结果, 也请不要使用子查询. 请把语句拆分成多句执行(科印系统有子查询)
3、不支持分布式事务、只支持同一数据库内的事务
4、暂不支持自动建表和跨库分表的功能
5、Atlas会屏蔽不带where条件的delete和update操
