```
apt-get install -y lsb-release
VER_LSB_REL=$(lsb_release -sc)
VER_MYSQL_CLUSTER=7.6

#VER_MYSQL_APT_CONFIG=0.8.11-1
### find config deb at official website https://dev.mysql.com/downloads/repo/apt/
## wget https://dev.mysql.com/get/mysql-apt-config_0.8.11-1_all.deb
#wget https://repo.mysql.com/mysql-apt-config_${VER_MYSQL_APT_CONFIG}_all.deb
#dpkg -i mysql-apt-config_${VER_MYSQL_APT_CONFIG}_all.deb
#echo "deb http://repo.mysql.com/apt/debian $(lsb_release -sc) mysql-cluster-7.6" | \
#    tee /etc/apt/sources.list.d/mysql.list

cat > /etc/apt/sources.list.d/mysql.list <<EEE
deb http://repo.mysql.com/apt/ubuntu/ ${VER_LSB_REL} mysql-apt-config
deb http://repo.mysql.com/apt/ubuntu/ ${VER_LSB_REL} mysql-cluster-${VER_MYSQL_CLUSTER}
deb http://repo.mysql.com/apt/ubuntu/ ${VER_LSB_REL} mysql-tools  
EEE
cat /etc/apt/sources.list.d/mysql.list

apt-get update

rm -f *.deb
cat > download_pkg.sh <<TTT
PACKAGE=\$*
apt-get download \$PACKAGE
apt-cache depends -i \$PACKAGE | awk '/Depends:\s\w/ {print \$2}' | xargs  apt-get download
TTT
#apt-get download mysql-client
sh download_pkg.sh mysql-client
sh download_pkg.sh mysql-cluster-community-server
```