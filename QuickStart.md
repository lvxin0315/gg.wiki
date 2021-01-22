## 准备
- 对于自建 MySQL , 需要先开启 Binlog 写入功能，配置 binlog-format 为 ROW 模式，my.cnf 中配置如下

```shell
[mysqld]
log-bin=mysql-bin # 开启 binlog
binlog-format=ROW # 选择 ROW 模式
server_id=1 # 配置 MySQL replaction 需要定义，不要和 canal 的 slaveId 重复
```

## 配置

```shell
debug = true
# MySQL user
user = "root"
# MySQL password
password = "root"
# MySQL port
port = 3306
# MySQL host
host = "127.0.0.1"
# Flavor = mysql or mariadb
flavor = "mysql"
# Use raw mode
raw = false
# Slave serverID
serverID = 111
# table 字段更新间隔时间（秒），理论上不需要设置很短
updateTableColumnTime = 600
# 基础的主题
subject = "gg."
```

## 启动

```shell
go run main.go
```