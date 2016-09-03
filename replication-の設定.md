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

