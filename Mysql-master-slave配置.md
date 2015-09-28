Mysql主从复制配置：    
**主从配置环境要求:**    
1、环境要求：数据库版本一致
2、数据库配置：    
master节点配置：    

       #vi /etc/my.cnf
       [mysqld]
       log-bin=mysql-bin   //[必须]启用二进制日志
       server-id=222      //[必须]服务器唯一ID，默认是1，一般取IP最后一段

slave节点配置：

       #vi /etc/my.cnf
       [mysqld]
       log-bin=mysql-bin   //[不是必须]启用二进制日志
       server-id=226      //[必须]服务器唯一ID，默认是1，一般取IP最后一段
       

重启mysql服务    
3、在主库上添加账户同步账号：    
1）   
```sql
mysql>GRANT REPLICATION SLAVE ON *.* to 'mysync'@'%' identified by 'q123456'; //一般不用root帐号，&ldquo;%&rdquo;表示所有客户端都可能连，只要帐号，密码正确，此处可用具体客户端IP代替，如192.168.193.137，加强安全。
```
2）查看主库状态获取Position 值，在从库中使用 ：  
  
     mysql>show master status; 
     +------------------+----------+--------------+------------------+   
     | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |    
     +------------------+----------+--------------+------------------+   
     | mysql-bin.000004 |      308 |              |                  |   
     +------------------+----------+--------------+------------------+  
     1 row in set (0.00 sec)  
        
       
4、配置从服务器要同步的主库：    
```sql
mysql>change master to master_host='192.168.145.222',master_user='mysync',master_password='q123456',
         master_log_file='mysql-bin.000004',master_log_pos=308;   //注意不要断开，308数字前后无单引号。308数字为主库中pos值
```    
5、查看从库状态：
```sql
mysql> show slave status\G

   *************************** 1. row ***************************

              Slave_IO_State: Waiting for master to send event
              Master_Host: 192.168.2.222  //主服务器地址
              Master_User: mysync   //授权帐户名，尽量避免使用root
              Master_Port: 3306    //数据库端口，部分版本没有此行
              Connect_Retry: 60
              Master_Log_File: mysql-bin.000004
              Read_Master_Log_Pos: 600     //#同步读取二进制日志的位置，大于等于Exec_Master_Log_Pos
              Relay_Log_File: ddte-relay-bin.000003
              Relay_Log_Pos: 251
              Relay_Master_Log_File: mysql-bin.000004
              Slave_IO_Running: Yes    //此状态必须YES
              Slave_SQL_Running: Yes     //此状态必须YES
                    ......

注：Slave_IO及Slave_SQL进程必须正常运行，即YES状态，否则都是错误的状态(如：其中一个NO均属错误)。

以上操作过程，主从服务器配置完成。
```    
6、测试，在主库中插入数据，查看从库同步数据是否成功。