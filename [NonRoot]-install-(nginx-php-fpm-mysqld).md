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
ls -al
sh download_pkg.sh nginx
sh download_pkg.sh php-fpm
sh download_pkg.sh mysql-server
sh download_pkg.sh libsodium-dev

#ls -al *.deb
for f in *.deb ; do
dpkg -x $f $SVRT
done

# tune config (fpm)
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
```

# run

```
$SVRT/usr/sbin/php-fpm$PHPFPMVER -F --fpm-config $SVRT/etc/php/$PHPFPMVER/fpm/php-fpm.conf
```
