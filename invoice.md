 1010  mkdir local
 1011  cd local
 1012  git clone https://github.com/jbboehr/php-psr.git
 1013  ls
 1014  cd php-psr
 1015  phpize
 1016  make
 1017  ./configure
 1018  make
 1019  make install
MacOS (Catalina)：显示Read-only file system:mount -uw /
sudo cp /usr/local/php5/php.d/50-extension-redis.ini /usr/local/php5/php.d/50-extension-psr.ini
extension=/usr/local/php5/lib/php/extensions/no-debug-non-zts-20180731/psr.so
sudo  mv  /usr/lib/php/extensions/no-debug-non-zts-20180731/psr.so /usr/local/php5/lib/php/extensions/no-debug-non-zts-20180731/

wget https://sourceforge.net/projects/re2c/files/0.16/re2c-0.16.tar.gz
tar zxf re2c-0.16.tar.gz
cd re2c-0.16
./configure
make && make install

 1195  wget https://github.com/phalcon/cphalcon/archive/refs/tags/v4.1.2.tar.gz
 1196  ls
 1197  tar xzvf v4.1.2.tar.gz
 1198  ls
 1199  cd cphalcon-4.1.2/build
 1200  sudo ./install

instar@INSTARs-Mac-mini-3 build % ls /usr/lib/php/extensions/no-debug-non-zts-20180731/
opcache.so	phalcon.so	xdebug.so	zip.so
instar@INSTARs-Mac-mini-3 build % php -i | grep extension
Additional .ini files parsed => /usr/local/php5/php.d/10-extension_dir.ini,
/usr/local/php5/php.d/20-extension-opcache.ini,

 1209  sudo /usr/local/php5-7.3.8-20190811-205217/sbin/php-fpm
 1210  ls /usr/local/php5/lib/php/extensions/no-debug-non-zts-20180731/phalcon.so
 1211  sudo cp /usr/lib/php/extensions/no-debug-non-zts-20180731/phalcon.so /usr/local/php5/lib/php/extensions/no-debug-non-zts-20180731/
 1212  sudo /usr/local/php5-7.3.8-20190811-205217/sbin/php-fpm
 1213  sudo killall php-fpm
 1214  sudo /usr/local/php5-7.3.8-20190811-205217/sbin/php-fpm
 1215  sudo chmod -R 777 /var/run/php-fpm.sock



2007  sudo wget -c http://cn2.php.net/distributions/php-5.6.40.tar.gz
 2008  tar xzvf php-5.6.40.tar.gz 
 2009  ll
 2010  ls
 2011  tar xzvf php-5.6.40.tar.gz 
 2012  sudo tar xzvf php-5.6.40.tar.gz 
 2013  cd php-5.6.40/
 2020  ln -s /usr/include/x86_64-linux-gnu/curl/ /usr/include/   Please reinstall the libcurl distribution
sudo ./configure --prefix=/usr/local/php56 --with-mysql --with-gd --enable-gd-native-ttf --enable-gd-jis-conv --with-freetype-dir=/usr/local/Cellar/freetype/2.9.1 --with-jpeg-dir=/usr/local/Cellar/libjpeg --with-png-dir=/usr/local/Cellar/libpng --with-libxml-dir=/usr/local/Cellar/libxml2 --with-zlib-dir=/usr/local/Cellar/zlib/1.2.11 --with-iconv=/usr/local/libiconv1.14 --enable-xml --enable-mbstring --enable-sockets --enable-simplexml --enable-soap --enable-mbstring=all --enable-sockets --enable-bcmath --enable-pdo --with-curl=/usr/local/Cellar/curl --with-config-file-path=/usr/local/php5.6/etc --with-mhash --enable-cli --enable-fpm --with-pdo-mysql
make
make install
Installing shared extensions:     /usr/local/php56/lib/php/extensions/no-debug-non-zts-20131226/
Installing PHP CLI binary:        /usr/local/php56/bin/
Installing PHP CLI man page:      /usr/local/php56/php/man/man1/
Installing PHP FPM binary:        /usr/local/php56/sbin/
Installing PHP FPM config:        /usr/local/php56/etc/
Installing PHP FPM man page:      /usr/local/php56/php/man/man8/
Installing PHP FPM status page:   /usr/local/php56/php/php/fpm/
Installing PHP CGI binary:        /usr/local/php56/bin/
Installing PHP CGI man page:      /usr/local/php56/php/man/man1/
Installing build environment:     /usr/local/php56/lib/php/build/
Installing header files:           /usr/local/php56/include/php/
Installing helper programs:       /usr/local/php56/bin/
  program: phpize
  program: php-config
Installing man pages:             /usr/local/php56/php/man/man1/
  page: phpize.1
  page: php-config.1
Installing PEAR environment:      /usr/local/php56/lib/php/
[PEAR] Archive_Tar    - installed: 1.4.4
[PEAR] Console_Getopt - installed: 1.4.1
[PEAR] Structures_Graph- installed: 1.1.1
[PEAR] XML_Util       - installed: 1.4.3
[PEAR] PEAR           - installed: 1.10.7
Wrote PEAR system config file at: /usr/local/php56/etc/pear.conf
You may want to add: /usr/local/php56/lib/php to your php.ini include_path
/usr/local/php56/php-5.6.40/build/shtool install -c ext/phar/phar.phar /usr/local/php56/bin
ln -s -f phar.phar /usr/local/php56/bin/phar
Installing PDO headers:           /usr/local/php56/include/php/ext/pdo/


 parallels@debian-gnu-linux-vm:/usr/local/php56$ sudo cp /usr/local/php56/etc/php-fpm.conf.default /usr/local/php56/etc/php-fpm.conf
parallels@debian-gnu-linux-vm:/usr/local/php56$ sudo sbin/php-fpm 


 2049  sudo apt update
 2050  sudo apt install apache2
 2051  sudo ufw status
 2052  sudo systemctl status apache2
sudo systemctl restart apache2
如果您只是在更改配置，Apache经常可以重新加载而无需断开连接。 为此，请使用以下命令：
sudo systemctl reload apache2
sudo apache2ctl configtest
sudo vi /etc/apache2/sites-available/


<Directory /usr/local/www/invocie>
    Options Indexes FollowSymLinks MultiViews
    Order allow,deny
    allow from all
    DirectoryIndex index.html index.php
    AllowOverride All
    options FollowSymLinks
   Order deny,allow
        Require all granted
        Allow from all
  </Directory>

sudo dscl . create /Groups/www-data 
sudo dscl . create /Users/www-data 



systemctl status cron.service 
root@internal-dev ~ # grep -r '/var/www/tengelmann/tengelmanncron/order/run.php' /etc/
/etc/cron.d/custom:* * * * * root /usr/bin/php /var/www/tengelmann/tengelmanncron/order/run.php >/dev/null 2>&1
root@internal-dev ~ # cat /etc/cron.d/custom
