1. 获取安装文件

    wget http://download.redis.io/redis-stable.tar.gz



2. 解压文件

    tar xzvf redis-stable.tar.gz



3. 进入目录

    cd redis-stable



4. 编译

    make



5. 安装

    make install



6. 设置配置文件路径

    mkdir -p /etc/redis
    cp redis.conf /etc/redis



7. 修改配置文件

    vi /etc/redis/redis.conf


    仅修改： daemonize yes 


8. 启动

    /usr/local/bin/redis-server /etc/redis/redis.conf


9. 查看启动

    ps -ef | grep redis  

10. 使用客户端

    redis-cli

    >set name david

    OK

    >get name

    "david"