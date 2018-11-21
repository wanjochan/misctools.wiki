```
mkdir -p nginx-phpfpm-mysql
cd nginx-phpfpm-mysql

cat > install_pkg.sh <<TTT
PACKAGE=\$*
apt-get download \$PACKAGE && apt-cache depends -i \$PACKAGE | awk '/Depends:/ {print \$2}' | xargs  apt-get download
TTT

cat install_pkg.sh
ls -al
sh install_pkg.sh nginx
sh install_pkg.sh php-fpm
sh install_pkg.sh mysql-server

for f in *.deb ; do
dpkg -x $f ./
done

```