# env

```
cat > env.sh <<TT1
export SVRT_PORT=\$*
export SVRT=\$HOME/server\$SVRT_PORT
export SVRT_SOFT=\$SVRT/soft
export SVRT_RUN=\$SVRT/run
export SVRT_WEB=\$SVRT/web
mkdir -p \$SVRT_RUN
mkdir -p \$SVRT_WEB
export LD_LIBRARY_PATH=\$SVRT_SOFT/usr/lib/x86_64-linux-gnu:\$LD_LIBRARY_PATH
export PHPFPMVER=7.2
TT1

echo SVRT_SOFT=$SVRT_SOFT
source env.sh 8888
echo SVRT_PORT=$SVRT_PORT
echo SVRT_SOFT=$SVRT_SOFT
```

# download and extract

```
cat > download_pkg.sh <<TTT
PACKAGE=\$*
apt-get download \$PACKAGE && \
apt-cache depends -i \$PACKAGE | \
awk '/Depends:/ {print \$2}' | \
xargs  apt-get download
TTT

rm *.deb
cat download_pkg.sh
sh download_pkg.sh nginx-light
#sh download_pkg.sh nginx-full
sh download_pkg.sh php-fpm
sh download_pkg.sh mysql-server
sh download_pkg.sh libsodium-dev
ls -al *.deb

for f in *.deb ; do
dpkg -x $f $SVRT_SOFT
done
echo SVRT_SOFT=$SVRT_SOFT
ls $SVRT_SOFT

# tune config
## fpm
sed "s#^include\s*=.*#include=$SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/*.conf#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
sed "s#^error_log\s*=.*#error_log=$SVRT_RUN/phpfpm.log#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
sed "s#^pid\s*=.*#pid=$SVRT_RUN/phpfpm.pid#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
sed "s#^listen\s*=.*#listen=$SVRT_RUN/phpfpm.sock#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^user\s*=.*#user=$USER#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^group\s*=.*#group=$USER#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^listen.owner\s*=.*#listen.owner=$USER#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^listen.group\s*=.*#listen.group=$USER#g" -i $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
#grep -Evn "^$|;" $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/php-fpm.conf 
grep -Ev "^$|;" $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/php-fpm.conf 
grep -Ev "^$|;" $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/pool.d/*

## nginx
source env.sh 8888
cat > $SVRT_SOFT/etc/nginx.conf <<TTT
daemon off;
#user $USER $USER;
pid        $SVRT_RUN/nginx.pid;
worker_processes  5;  ## Default: 1
error_log  $SVRT_RUN/error.log error;
worker_rlimit_nofile 8192;
#include /etc/nginx/modules-enabled/*.conf;
events {
  worker_connections  4096;  ## Default: 1024
}
http {
access_log  $SVRT_RUN/access.log;
error_log  $SVRT_RUN/error.log;
client_body_temp_path $SVRT_RUN/client_body;
fastcgi_temp_path $SVRT_RUN/fastcgi_temp;
proxy_temp_path $SVRT_RUN/proxy_temp;
scgi_temp_path $SVRT_RUN/scgi_temp;
uwsgi_temp_path $SVRT_RUN/uwsgi_temp;
server {
listen $SVRT_PORT;
server_name ips.partner.net.au;
location ~ \.php$ {
root           $SVRT_WEB;
fastcgi_pass  unix:$SVRT_RUN/phpfpm.sock;
try_files $uri /index.php =404;
fastcgi_split_path_info ^(.+\.php)(/.+)$;
fastcgi_index  index.php;
fastcgi_param  SCRIPT_FILENAME  \$document_root\$fastcgi_script_name;
include        $SVRT_SOFT/etc/nginx/fastcgi_params;
}
}
}
TTT
grep -Ev "^$|#" $SVRT_SOFT/etc/nginx.conf 
$SVRT_SOFT/usr/sbin/nginx -q -T -g "error_log /dev/stderr;" -p $SVRT_RUN -c $SVRT_SOFT/etc/nginx.conf

```

# run

```
# fpm
source env.sh 8888 && $SVRT_SOFT/usr/sbin/php-fpm$PHPFPMVER -F --fpm-config $SVRT_SOFT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
# nginx
source env.sh 8888 && $SVRT_SOFT/usr/sbin/nginx -p $SVRT_RUN -c $SVRT_SOFT/etc/nginx.conf
```

# TODO

```
# TODO more config
#        sendfile on;
#        tcp_nopush on;
#        tcp_nodelay on;
#        keepalive_timeout 65;
#        types_hash_max_size 2048;
#        # server_tokens off;
#        # server_names_hash_bucket_size 64;
#        # server_name_in_redirect off;
#        include /etc/nginx/mime.types;
#        default_type application/octet-stream;
#        gzip on;
#        # gzip_vary on;
#        # gzip_proxied any;
#        # gzip_comp_level 6;
#        # gzip_buffers 16 8k;
#        # gzip_http_version 1.1;
#        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
```
