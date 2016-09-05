**注意！**　マスタとスレイブの mysql のバージョンを一致させる

### １．マスタでバイナリログを有効にする

```
[mysqld]
log-bin=mysql-bin
server-id=1
```

設定を変更した場合は、再起動。

### ２．スレイブで server-id を設定

```
[mysqld]
server-id=2
```

server-id はネットワーク内でユニークなものに。変更後、再起動。

### ３．マスタバイナリログの位置の取得

```
flush tables with read lock  #現在のセッションが終了するまで、ロックされる
show master status\G         #File:..., Position:... を取得する
```

### ４．スナップショットの作成

```
mysqldump --default-character-set=utf8 --databases myclinic intraclinci >dump.sql
```

### ５．スナップショットのスレイブへのアップロード

上記の dump.sql をスレイブのあるマシンに移行させ、スレイブで以下を実行。 

```
mysql -u root -p myclinic --default-character-set=utf8 <dump.sql
```

### ６．スレイブのスタート

スレイブで以下を ``root`` で実行。

```
change master to
master_host='192.168....',
master_user='...',
master_password='...',
master_log_file='...',
master_log_pos=...;

start slave

show slave status\G

```



