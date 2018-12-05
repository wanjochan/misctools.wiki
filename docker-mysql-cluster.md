# latest

```
#export SVRT_PORT=8888

cd $HOME
rm -f /etc/apt/sources.list.d/mysql.list
apt-get install -y lsb-release
export VER_LSB_REL=$(lsb_release -sc)
export VER_MYSQL_CLUSTER=7.6
export KEY_APT=8C718D3B5072E1F5

cat > /etc/apt/sources.list.d/mysql.list <<EEE
deb http://repo.mysql.com/apt/ubuntu/ ${VER_LSB_REL} mysql-apt-config
deb http://repo.mysql.com/apt/ubuntu/ ${VER_LSB_REL} mysql-cluster-${VER_MYSQL_CLUSTER}
deb http://repo.mysql.com/apt/ubuntu/ ${VER_LSB_REL} mysql-tools  
deb-src http://repo.mysql.com/apt/ubuntu/ xenial mysql-cluster-${VER_MYSQL_CLUSTER}
EEE
cat /etc/apt/sources.list.d/mysql.list

apt-key adv --keyserver pgp.mit.edu --recv-keys ${KEY_APT}
apt-get update

rm -f *.deb
cat > download_pkg.sh <<TTT
PACKAGE=\$*
apt-get download \$PACKAGE
apt-cache depends -i \$PACKAGE | awk '/Depends:\s\w/ {print \$2}' | xargs  apt-get download
TTT
#sh download_pkg.sh mysql-client
sh download_pkg.sh mysql-cluster-community-server
sh download_pkg.sh mysql-cluster-community-management-server
sh download_pkg.sh mysql-cluster-community-data-node

ls -al *.deb

export SVRT_SOFT=$HOME/server${SVRT_PORT}/soft
mkdir -p $SVRT_SOFT
for f in *.deb ; do
dpkg -x $f $SVRT_SOFT
done
echo SVRT_SOFT=$SVRT_SOFT
#ls $SVRT_SOFT
ls -al $SVRT_SOFT/usr/bin/mysqld_safe
$SVRT_SOFT/usr/bin/mysqld_safe --help
```

# run

```
sed "s#^lc-messages-dir\s*=.*#lc-messages-dir=$SVRT_SOFT/usr/share/mysql#g" -i  $SVRT_SOFT/etc/mysql/mysql.conf.d/mysqld.cnf

#$SVRT_SOFT/etc/mysql/mysql.conf.d/mysqld.cnf

$SVRT_SOFT/usr/sbin/mysqld --no-defaults \
--lc-messages-dir=$SVRT_SOFT/usr/share/mysql \
--socket=$SVRT_RUN/mysql$SVRT_PORT.sock \
--datadir=/data/data$SVRT_PORT/datadir/ \
--secure-file-priv=$SVRT_RUN \
--user=$USER --explicit_defaults_for_timestamp \
--verbose --help

```

# test only

```

#VER_MYSQL_APT_CONFIG=0.8.11-1
### find config deb at official website https://dev.mysql.com/downloads/repo/apt/
## wget https://dev.mysql.com/get/mysql-apt-config_0.8.11-1_all.deb
#wget https://repo.mysql.com/mysql-apt-config_${VER_MYSQL_APT_CONFIG}_all.deb
#dpkg -i mysql-apt-config_${VER_MYSQL_APT_CONFIG}_all.deb
#echo "deb http://repo.mysql.com/apt/debian $(lsb_release -sc) mysql-cluster-7.6" | \
#    tee /etc/apt/sources.list.d/mysql.list

```
