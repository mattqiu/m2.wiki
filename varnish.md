sudo netstat -nlpt
/usr/local/bin/varnishhist
sudo killall varnishd
sudo vi /etc/varnish/default.vcl 
sudo /usr/local/nginx/sbin/nginx -c /usr/local/nginx/conf/nginx.conf
sudo /usr/local/nginx/sbin/nginx -s stop
sudo varnishlog
sudo  varnishncsa 
 curl -I -v --location-trusted 'http://192.168.2.52'
systemctl status varnish

sudo systemctl edit --full varnish.service


systemctl status varnish 
varnishd -d -f /etc/varnish/default.vcl    

   CGroup: /system.slice/varnish.service
           ├─16037 /usr/sbin/varnishd -j unix,user=vcache -F -a :6081 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,256m
           └─16068 /usr/sbin/varnishd -j unix,user=vcache -F -a :6081 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,256m






brew install \
    autoconf \
    automake \
    pkg-config \
    libtool \
    docutils \
    sphinx-doc
 
git clone https://github.com/varnishcache/varnish-cache

1022  cd varnish-cache
sudo ln -s /usr/local/bin/glibtoolize /usr/local/bin/libtoolize
 1023  sh autogen.sh
 1024  sudo sh autogen.sh
 1025  brew install libtoolize
 1026  sudo sh autogen.sh
 1027  brew install libtool
 1028  brew upgrade libtool
 1029  sudo sh autogen.sh
 1030  which autoconf
 1031  autoconf
 1032  autoconfa
 1033  sudo ln -s /usr/local/bin/glibtoolize /usr/local/bin/libtoolize
 1034  sudo sh autogen.sh
 1035  sh configure

sh autogen.sh
sh configure
make