```
cat > download_pkg.sh <<TTT
PACKAGE=\$*
apt-get download \$PACKAGE && \
apt-cache depends -i \$PACKAGE | \
awk '/Depends:/ {print \$2}' | \
xargs  apt-get download
TTT

cat download_pkg.sh
ls -al
sh download_pkg.sh nginx
sh download_pkg.sh php-fpm
sh download_pkg.sh mysql-server
sh download_pkg.sh libsodium-dev

#
export SVRT=$HOME/nginx-phpfpm-mysql
ls -al *.deb
for f in *.deb ; do
dpkg -x $f $SVRT
done

export LD_LIBRARY_PATH=$SVRT/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH
echo $LD_LIBRARY_PATH

#
$SVRT/usr/sbin/php-fpm7.2 -h

```