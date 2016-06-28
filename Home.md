Welcome to the buyershow 淘宝买家秀 wiki!

## Redis

### Install redis
```
wget http://download.redis.io/releases/redis-3.2.1.tar.gz
tar xzf redis-3.2.1.tar.gz
cd redis-3.2.1
make
```
### Issue 1
```
$ redis-server
16373:C 27 Jun 07:37:46.096 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server /path/to/redis.conf
16373:M 27 Jun 07:37:46.097 * Increased maximum number of open files to 10032 (it was originally set to 1024).
                _._
           _.-``__ ''-._
      _.-``    `.  `_.  ''-._           Redis 3.2.1 (00000000/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._
 (    '      ,       .-`  | `,    )     Running in standalone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
 |    `-._   `._    /     _.-'    |     PID: 16373
  `-._    `-._  `-./  _.-'    _.-'
 |`-._`-._    `-.__.-'    _.-'_.-'|
 |    `-._`-._        _.-'_.-'    |           http://redis.io
  `-._    `-._`-.__.-'_.-'    _.-'
 |`-._`-._    `-.__.-'    _.-'_.-'|
 |    `-._`-._        _.-'_.-'    |
  `-._    `-._`-.__.-'_.-'    _.-'
      `-._    `-.__.-'    _.-'
          `-._        _.-'
              `-.__.-'

16373:M 27 Jun 07:37:46.099 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
16373:M 27 Jun 07:37:46.099 # Server started, Redis version 3.2.1
16373:M 27 Jun 07:37:46.099 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
16373:M 27 Jun 07:37:46.099 # WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis. To fix this issue run the command 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' as root, and add it to your /etc/rc.local in order to retain the setting after a reboot. Redis must be restarted after THP is disabled.
16373:M 27 Jun 07:37:46.099 * DB loaded from disk: 0.000 seconds
16373:M 27 Jun 07:37:46.100 * The server is now ready to accept connections on port 6379
```

### How to fix
```
echo 'vm.overcommit_memory = 1' >> /etc/sysctl.conf
echo 'sysctl -w net.core.somaxconn=65535' >> /etc/sysctl.conf
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' >> /etc/rc.local
sysctl -p
```

### Start in background
```
ln -s /usr/local/redis/src/redis-server /usr/local/bin/redis-server
nohup redis-server &> /var/log/redis.log
```