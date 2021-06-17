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
sudo ./configure --prefix=/usr/local/php56 --with-mysql --with-gd --enable-gd-native-ttf --enable-gd-jis-conv --with-freetype-dir=/usr/local/Cellar/freetype/2.9.1 --with-jpeg-dir=/usr/local/Cellar/libjpeg --with-png-dir=/usr/local/Cellar/libpng --with-libxml-dir=/usr/local/Cellar/libxml2 --with-zlib-dir=/usr/local/Cellar/zlib/1.2.11 --with-iconv=/usr/local/Cellar/libiconv/1.15 --enable-xml --enable-mbstring --enable-sockets --enable-simplexml --enable-soap --enable-mbstring=all --enable-sockets --enable-bcmath --enable-pdo --with-curl=/usr/local/Cellar/curl --with-config-file-path=/usr/local/php5.6/etc --with-mhash --enable-cli --enable-fpm --with-pdo-mysql

 