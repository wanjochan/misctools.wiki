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
for f in *.deb ; do
dpkg -x $f $HOME/nginx-phpfpm-mysql
done
ls -al *.deb
```