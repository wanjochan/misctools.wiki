# env

```
export SVRT=$HOME/nginx-phpfpm-mysql
mkdir -p $HOME/run
export LD_LIBRARY_PATH=$SVRT/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH
echo $LD_LIBRARY_PATH
export PHPFPMVER=7.2
export 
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
dpkg -x $f $SVRT
done

# tune config
## fpm
sed "s#^include\s*=.*#include=$SVRT/etc/php/$PHPFPMVER/fpm/pool.d/*.conf#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
sed "s#^error_log\s*=.*#error_log=$HOME/run/phpfpm.log#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
sed "s#^pid\s*=.*#pid=$HOME/run/phpfpm.pid#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
sed "s#^listen\s*=.*#listen=$HOME/run/phpfpm.sock#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^user\s*=.*#user=$USER#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^group\s*=.*#group=$USER#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^listen.owner\s*=.*#listen.owner=$USER#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
sed "s#^listen.group\s*=.*#listen.group=$USER#g" -i $SVRT/etc/php/$PHPFPMVER/fpm/pool.d/www.conf
#grep -Evn "^$|;" $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf 
grep -Ev "^$|;" $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf 
grep -Ev "^$|;" $SVRT/etc/php/$PHPFPMVER/fpm/pool.d/*

## nginx
cat > $SVRT/etc/nginx.conf <<TTT
#user $USER $USER;
pid        $HOME/run/nginx.pid;
worker_processes  5;  ## Default: 1
worker_rlimit_nofile 8192;
#include /etc/nginx/modules-enabled/*.conf;
events {
  worker_connections  4096;  ## Default: 1024
}
http {
client_body_temp_path $HOME/run/client_body;
fastcgi_temp_path $HOME/run/fastcgi_temp;
proxy_temp_path $HOME/run/proxy_temp;
scgi_temp_path $HOME/run/scgi_temp;
uwsgi_temp_path $HOME/run/uwsgi_temp;
error_log  $HOME/run/error.log;
server {
listen 8888;
server_name gdgdocs.org www.gdgdocs.org;
location / {
	rewrite ^(.*)$ https://www.gdgdocs.org$1 permanent;
}
}
}
TTT
grep -Ev "^$|#" $SVRT/etc/nginx.conf 
$SVRT/usr/sbin/nginx -T -p $HOME/run -c $SVRT/etc/nginx.conf

#        ##
#        # Basic Settings
#        ##
#
#        sendfile on;
#        tcp_nopush on;
#        tcp_nodelay on;
#        keepalive_timeout 65;
#        types_hash_max_size 2048;
#        # server_tokens off;
#
#        # server_names_hash_bucket_size 64;
#        # server_name_in_redirect off;
#
#        include /etc/nginx/mime.types;
#        default_type application/octet-stream;
#
#        ##
#        # SSL Settings
#        ##
#
#        ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
#        ssl_prefer_server_ciphers on;
#
#        ##
#        # Logging Settings
#        ##
#
#        access_log /var/log/nginx/access.log;
#        error_log /var/log/nginx/error.log;
#
#        ##
#        # Gzip Settings
#        ##
#
#        gzip on;
#
#        # gzip_vary on;
#        # gzip_proxied any;
#        # gzip_comp_level 6;
#        # gzip_buffers 16 8k;
#        # gzip_http_version 1.1;
#        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
#
#        ##
#        # Virtual Host Configs
#        ##
#
#        include /etc/nginx/conf.d/*.conf;
#        include /etc/nginx/sites-enabled/*;
#$SVRT/usr/sbin/nginx -c $SVRT/etc/nginx.conf
#$SVRT/usr/sbin/nginx -p $SVRT -c $SVRT/etc/nginx.conf

```

# run

```
$SVRT/usr/sbin/php-fpm$PHPFPMVER -F --fpm-config $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
```
