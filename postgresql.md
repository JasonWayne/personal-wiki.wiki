MAC下postgresql的基本安装和使用
<http://www.cnblogs.com/shineqiujuan/p/4703304.html>

# 启动
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start

# 关闭
pg_ctl -D /usr/local/var/postgres stop -s -m fast
