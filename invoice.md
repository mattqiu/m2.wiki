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



