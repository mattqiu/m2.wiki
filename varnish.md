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

Use composer self-update --rollback to return to version 2.0.12

select * from core_config_data where path like '%hsts%';
select * from core_config_data where path like '%insecure%';
update core_config_data set value=1 where config_id=2993;
update core_config_data set value=1 where config_id=2994;

 systemctl edit --full varnish.service

ssh root@m2.instar.de -p 45454
killall nginx                                                                                                                                                              
 killall varnishd   
systemctl status varnish
systemctl start varnish 
varnishd -d -f /etc/varnish/default.vcl    

   CGroup: /system.slice/varnish.service
           ├─16037 /usr/sbin/varnishd -j unix,user=vcache -F -a :6081 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,256m
           └─16068 /usr/sbin/varnishd -j unix,user=vcache -F -a :6081 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,256m

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Port 443;
}


tail -f /var/log/nginx/*


 3425  cat  /etc/nginx/conf.d/default.conf
 3426  cat /etc/varnish/default.vcl
 3427  systemctl edit --full varnish.service
 3428  cat nginx.conf.sample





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


cat /etc/default/varnish                                                                                                                     
# Configuration file for varnish
#
# /etc/init.d/varnish expects the variables $DAEMON_OPTS, $NFILES and $MEMLOCK
# to be set from this shell script fragment.
#
# Note: If systemd is installed, this file is obsolete and ignored.  Please see 
# /usr/share/doc/varnish/examples/varnish.systemd-drop-in.conf

# Should we start varnishd at boot?  Set to "no" to disable.
START=yes

# Maximum number of open files (for ulimit -n)
NFILES=131072

# Maximum locked memory size (for ulimit -l)
# Used for locking the shared memory log in memory.  If you increase log size,
# you need to increase this number as well
MEMLOCK=82000

# Default varnish instance name is the local nodename.  Can be overridden with
# the -n switch, to have more instances on a single server.
# You may need to uncomment this variable for alternatives 1 and 3 below.
# INSTANCE=$(uname -n)

# This file contains 4 alternatives, please use only one.

## Alternative 1, Minimal configuration, no VCL
#
# Listen on port 6081, administration on localhost:6082, and forward to
# content server on localhost:8080.  Use a 1GB fixed-size cache file.
#
# This example uses the INSTANCE variable above, which you need to uncomment.
#
# DAEMON_OPTS="-a :6081 \
#              -T localhost:6082 \
# 	     -b localhost:8080 \
# 	     -u varnish -g varnish \
#            -S /etc/varnish/secret \
# 	     -s file,/var/lib/varnish/$INSTANCE/varnish_storage.bin,1G"


## Alternative 2, Configuration with VCL
#
# Listen on port 6081, administration on localhost:6082, and forward to
# one content server selected by the vcl file, based on the request.
#
DAEMON_OPTS="-a :6081 \
             -T localhost:6082 \
             -f /etc/varnish/default.vcl \
             -S /etc/varnish/secret \
             -s malloc,256m"


## Alternative 3, Advanced configuration
#
# This example uses the INSTANCE variable above, which you need to uncomment.
#
# See varnishd(1) for more information.
#
# # Main configuration file. You probably want to change it :)
# VARNISH_VCL_CONF=/etc/varnish/default.vcl
#
# # Default address and port to bind to
# # Blank address means all IPv4 and IPv6 interfaces, otherwise specify
# # a host name, an IPv4 dotted quad, or an IPv6 address in brackets.
# VARNISH_LISTEN_ADDRESS=
# VARNISH_LISTEN_PORT=6081
#
# # Telnet admin interface listen address and port
# VARNISH_ADMIN_LISTEN_ADDRESS=127.0.0.1
# VARNISH_ADMIN_LISTEN_PORT=6082
#
# # Cache file location
# VARNISH_STORAGE_FILE=/var/lib/varnish/$INSTANCE/varnish_storage.bin
#
# # Cache file size: in bytes, optionally using k / M / G / T suffix,
# # or in percentage of available disk space using the % suffix.
# VARNISH_STORAGE_SIZE=1G
#
# # File containing administration secret
# VARNISH_SECRET_FILE=/etc/varnish/secret
# 
# # Backend storage specification
# VARNISH_STORAGE="file,${VARNISH_STORAGE_FILE},${VARNISH_STORAGE_SIZE}"
#
# # Default TTL used when the backend does not specify one
# VARNISH_TTL=120
#
# # DAEMON_OPTS is used by the init script.  If you add or remove options, make
# # sure you update this section, too.
# DAEMON_OPTS="-a ${VARNISH_LISTEN_ADDRESS}:${VARNISH_LISTEN_PORT} \
#              -f ${VARNISH_VCL_CONF} \
#              -T ${VARNISH_ADMIN_LISTEN_ADDRESS}:${VARNISH_ADMIN_LISTEN_PORT} \
#              -t ${VARNISH_TTL} \
# 	       -S ${VARNISH_SECRET_FILE} \
#              -s ${VARNISH_STORAGE}"
#


## Alternative 4, Do It Yourself
#
# DAEMON_OPTS=""


cat /etc/nginx/conf.d/default.conf                                                                                                           
server {
    listen 80;
    listen [::]:80;
    server_name www.instar.com;

    return 301 https://$server_name$request_uri;
}

upstream fastcgi_backend {
    server unix:/run/php/php7.3-fpm.sock;
}

server {
    listen 8080;
    server_name www.instar.com;
    # index index.php index.html;
    set $MAGE_MODE developer; # or production
    set $MAGE_DEBUG_SHOW_ARGS 1;
    set $MAGE_ROOT /var/www/magento2;
    fastcgi_read_timeout 600;
    proxy_read_timeout 600;
    include /var/www/magento2/nginx.conf.sample;

    location ~ (index|get|static|report|404|503)\.php$ {
        fastcgi_pass   unix:/run/php/php7.0-fpm.sock;
        fastcgi_buffers 1024 4k;
        fastcgi_read_timeout 600s;
        fastcgi_connect_timeout 600s;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        # fastcgi_param  HTTPS "on";
        # fastcgi_param  HTTP_X_FORWARDED_PROTO "https";
        # fastcgi_param  PHP_FLAG  "session.auto_start=off \n suhosin.session.cryptua=off";
        # fastcgi_param  PHP_VALUE "memory_limit=768M \n max_execution_time=600";
        include        fastcgi_params;
    }

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
        proxy_read_timeout 600s;
        proxy_connect_timeout 75s;
        proxy_headers_hash_max_size 5120000;
        proxy_headers_hash_bucket_size 640000;
    }
    #proxy the php scripts to php-fpm
    location ~ \.php$ {
        include /etc/nginx/fastcgi.conf;
        fastcgi_intercept_errors on;
        #fastcgi_pass 127.0.0.1: 9000;
        fastcgi_pass unix:/var/run/php7.3-fpm.sock;
    }

    location ^~ /app/etc {
        return 404;
    }
}

server {

    if ($host = instar.com) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.at) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.at) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.de) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.de) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.fr) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.fr) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.dk) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.dk) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.cn) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.cn) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.co.uk) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.co.uk) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.it) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.it) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.mx) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.mx) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.pt) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.pt) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.es) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.es) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.gr) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.gr) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.ae) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.ae) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.nl) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.nl) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.uk) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.uk) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.bg) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.bg) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.cn.com) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.cn.com) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.ie) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.ie) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.ir) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.ir) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.li) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.li) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.ro) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.ro) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = www.instar.shopping) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    if ($host = instar.shopping) {
        return 301 https://www.instar.com$request_uri;
    } # added by instar
    
    listen 443 ssl http2 default_server;
    listen [::]:443 ssl;
    server_name www.instar.de instar.de www.instar.com instar.com www.instar.at instar.at www.instar.mx instar.mx www.instar.co.uk instar.co.uk www.instar.fr instar.fr www.instar.cn instar.cn www.instar.nl instar.nl www.instar.it instar.it www.instar.pt instar.pt www.instar.es instar.es www.instar.dk instar.dk www.instar.gr instar.gr www.instar.ae instar.ae www.instar.uk instar.uk www.instar.bg instar.bg www.instar.cn.com instar.cn.com www.instar.ie instar.ie www.instar.ir instar.ir www.instar.li instar.li www.instar.ro instar.ro www.instar.shopping instar.shopping ssl on;
    client_max_body_size 200m;
    # proxy_headers_hash_max_size 512;
    # proxy_headers_hash_bucket_size 64;
    # ssl_certificate /etc/nginx/pems/public_cert.pem;
    # ssl_certificate_key /etc/nginx/pems/privat_key.pem;
    ssl_certificate /etc/letsencrypt/live/www.instar.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www.instar.com/privkey.pem; # managed by Certbot
    include /etc/nginx/ssl/ssl-params.conf;
    include /etc/nginx/conf.d/header.conf;

    location / {
        proxy_pass http://127.0.0.1:6081;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Port 443;
        proxy_buffer_size 128k;
        proxy_buffers 4 256k;
        proxy_busy_buffers_size 256k;
        fastcgi_buffer_size 32k;
        fastcgi_buffers 4 128k;
    }
}


cat /etc/varnish/default.vcl                                                                                                                 
# VCL version 5.0 is not supported so it should be 4.0 even though actually used Varnish version is 6
vcl 4.0;

import std;
# The minimal Varnish version is 6.0
# For SSL offloading, pass the following header in your proxy server or load balancer: 'SSL-OFFLOADED: https'

backend default {
    .host = "localhost";
    .port = "8080";
    .first_byte_timeout = 6000s;


    #.probe = {
    #    .url = "/health_check.php";
    #    .timeout = 2s;
    #    .interval = 5s;
    #    .window = 10;
    #    .threshold = 5;
   #}
}

acl purge {
"127.0.0.1";
    "localhost";
}

sub vcl_recv {

if (req.restarts > 0) { set req.hash_always_miss = true; }
set req.http.X-Varnish-Esi-Level = req.esi_level;

if (req.url ~ "^/404") {
        return (synth(999, "make 404 error explicitly"));
    }




    if (req.method == "PURGE") {
        if (client.ip !~ purge) {
            return (synth(405, "Method not allowed"));
        }
        # To use the X-Pool header for purging varnish during automated deployments, make sure the X-Pool header
        # has been added to the response in your backend server config. This is used, for example, by the
        # capistrano-magento2 gem for purging old content from varnish during it's deploy routine.
        if (!req.http.X-Magento-Tags-Pattern && !req.http.X-Pool) {
            return (synth(400, "X-Magento-Tags-Pattern or X-Pool header required"));
        }
        if (req.http.X-Magento-Tags-Pattern) {
          ban("obj.http.X-Magento-Tags ~ " + req.http.X-Magento-Tags-Pattern);
        }
        if (req.http.X-Pool) {
          ban("obj.http.X-Pool ~ " + req.http.X-Pool);
        }
        return (synth(200, "Purged"));
    }

    if (req.method != "GET" &&
        req.method != "HEAD" &&
        req.method != "PUT" &&
        req.method != "POST" &&
        req.method != "TRACE" &&
        req.method != "OPTIONS" &&
        req.method != "DELETE") {
          /* Non-RFC2616 or CONNECT which is weird. */
          return (pipe);
    }

    # We only deal with GET and HEAD by default
    if (req.method != "GET" && req.method != "HEAD") {
        return (pass);
    }

    # Bypass shopping cart, checkout and search requests
    if (req.url ~ "/checkout" || req.url ~ "/catalogsearch") {
        return (pass);
    }

    # Bypass health check requests
    if (req.url ~ "/pub/health_check.php") {
        return (pass);
    }

    # Set initial grace period usage status
    set req.http.grace = "none";

    # normalize url in case of leading HTTP scheme and domain
    set req.url = regsub(req.url, "^http[s]?://", "");

    # collect all cookies
    std.collect(req.http.Cookie);

    # Compression filter. See https://www.varnish-cache.org/trac/wiki/FAQ/Compression
    if (req.http.Accept-Encoding) {
        if (req.url ~ "\.(jpg|jpeg|png|gif|gz|tgz|bz2|tbz|mp3|ogg|swf|flv)$") {
            # No point in compressing these
            unset req.http.Accept-Encoding;
        } elsif (req.http.Accept-Encoding ~ "gzip") {
            set req.http.Accept-Encoding = "gzip";
        } elsif (req.http.Accept-Encoding ~ "deflate" && req.http.user-agent !~ "MSIE") {
            set req.http.Accept-Encoding = "deflate";
        } else {
            # unknown algorithm
            unset req.http.Accept-Encoding;
        }
    }

    # Remove all marketing get parameters to minimize the cache objects
    if (req.url ~ "(\?|&)(gclid|cx|ie|cof|siteurl|zanpid|origin|fbclid|mc_[a-z]+|utm_[a-z]+|_bta_[a-z]+)=") {
        set req.url = regsuball(req.url, "(gclid|cx|ie|cof|siteurl|zanpid|origin|fbclid|mc_[a-z]+|utm_[a-z]+|_bta_[a-z]+)=[-_A-z0-9+()%.]+&?", "");
        set req.url = regsub(req.url, "[?|&]+$", "");
    }

    # Static files caching
    if (req.url ~ "^/(pub/)?(media|static)/") {
        # Static files should not be cached by default
        return (pass);

        # But if you use a few locales and don't use CDN you can enable caching static files by commenting previous line (#return (pass);) and uncommenting next 3 lines
        #unset req.http.Https;
        #unset req.http.SSL-OFFLOADED;
        #unset req.http.Cookie;
    }

    return (hash);
}

sub vcl_hash {
    if (req.http.cookie ~ "X-Magento-Vary=") {
        hash_data(regsub(req.http.cookie, "^.*?X-Magento-Vary=([^;]+);*.*$", "\1"));
    }

    # For multi site configurations to not cache each other's content
    if (req.http.host) {
        hash_data(req.http.host);
    } else {
        hash_data(server.ip);
    }

    # To make sure http users don't see ssl warning
    if (req.http.SSL-OFFLOADED) {
        hash_data(req.http.SSL-OFFLOADED);
    }
    

    if (req.url ~ "/graphql") {
        call process_graphql_headers;
    }
}

sub process_graphql_headers {
    if (req.http.Store) {
        hash_data(req.http.Store);
    }
    if (req.http.Content-Currency) {
        hash_data(req.http.Content-Currency);
    }
}

sub vcl_backend_response {

    set beresp.grace = 3d;

    if (beresp.http.content-type ~ "text") {
        set beresp.do_esi = true;
    }

    if (bereq.url ~ "\.js$" || beresp.http.content-type ~ "text") {
        set beresp.do_gzip = true;
    }

    if (beresp.http.X-Magento-Debug) {
        set beresp.http.X-Magento-Cache-Control = beresp.http.Cache-Control;
    }

    # cache only successfully responses and 404s
    if (beresp.status != 200 && beresp.status != 404) {
        set beresp.ttl = 0s;
        set beresp.uncacheable = true;
        return (deliver);
    } elsif (beresp.http.Cache-Control ~ "private") {
        set beresp.uncacheable = true;
        set beresp.ttl = 86400s;
        return (deliver);
    }















    # validate if we need to cache it and prevent from setting cookie
    if (beresp.ttl > 0s && (bereq.method == "GET" || bereq.method == "HEAD")) {
        unset beresp.http.set-cookie;
    }

   # If page is not cacheable then bypass varnish for 2 minutes as Hit-For-Pass
   if (beresp.ttl <= 0s ||
       beresp.http.Surrogate-control ~ "no-store" ||
       (!beresp.http.Surrogate-Control &&
       beresp.http.Cache-Control ~ "no-cache|no-store") ||
       beresp.http.Vary == "*") {
        # Mark as Hit-For-Pass for the next 2 minutes
        set beresp.ttl = 120s;
        set beresp.uncacheable = true;
    }

    return (deliver);
}

sub vcl_deliver {
    if (resp.http.X-Magento-Debug) {
        if (resp.http.x-varnish ~ " ") {
            set resp.http.X-Magento-Cache-Debug = "HIT";
            set resp.http.Grace = req.http.grace;
        } else {
            set resp.http.X-Magento-Cache-Debug = "MISS";
        }
    } else {
        unset resp.http.Age;
    }

    # Not letting browser to cache non-static files.
    if (resp.http.Cache-Control !~ "private" && req.url !~ "^/(pub/)?(media|static)/") {
        set resp.http.Pragma = "no-cache";
        set resp.http.Expires = "-1";
        set resp.http.Cache-Control = "no-store, no-cache, must-revalidate, max-age=0";
    }

    unset resp.http.X-Magento-Debug;
    unset resp.http.X-Magento-Tags;
    unset resp.http.X-Powered-By;
    unset resp.http.Server;
    unset resp.http.X-Varnish;
    unset resp.http.Via;
    unset resp.http.Link;
}

sub vcl_hit {
    if (obj.ttl >= 0s) {
        # Hit within TTL period
        return (deliver);
    }
    if (std.healthy(req.backend_hint)) {
        if (obj.ttl + 300s > 0s) {
            # Hit after TTL expiration, but within grace period
            set req.http.grace = "normal (healthy server)";
            return (deliver);
        } else {
            # Hit after TTL and grace expiration
            return (restart);
        }
    } else {
        # server is not healthy, retrieve from cache
        set req.http.grace = "unlimited (unhealthy server)";
        return (deliver);
    }
}

systemctl edit --full varnish.service
[Unit]
Description=Varnish HTTP accelerator
Documentation=https://www.varnish-cache.org/docs/6.1/ man:varnishd

[Service]
Type=simple
LimitNOFILE=131072
LimitMEMLOCK=82000
ExecStart=
ExecStart=/usr/sbin/varnishd -j unix,user=vcache -F -a :6081 -T localhost:6082 -p feature=+esi_ignore_https -p thread_pool_stack=1280k -p workspa$
ExecReload=/usr/share/varnish/varnishreload
ProtectSystem=full
ProtectHome=true
PrivateTmp=true
PrivateDevices=true

[Install]
WantedBy=multi-user.target


> # bin/magento config:show |grep -i cache                                                                                           [±master ●●]

system/external_page_cache/enabled - 0
system/full_page_cache/varnish/access_list - localhost
system/full_page_cache/varnish/backend_host - localhost
system/full_page_cache/varnish/backend_port - 8080
system/full_page_cache/varnish/grace_period - 300
system/full_page_cache/caching_application - 2








cat nginx.conf.sample                                                                                                            [±master ●●]
## Example configuration:
# upstream fastcgi_backend {
#    # use tcp connection
#    # server  127.0.0.1:9000;
#    # or socket
#    server   unix:/var/run/php/php7.0-fpm.sock;
# }
# server {
#    listen 80;
#    server_name mage.dev;
#    set $MAGE_ROOT /var/www/magento2;
#    set $MAGE_DEBUG_SHOW_ARGS 1;
#    include /vagrant/magento2/nginx.conf.sample;
# }
#
## Optional override of deployment mode. We recommend you use the
## command 'bin/magento deploy:mode:set' to switch modes instead.
##
## set $MAGE_MODE default; # or production or developer
##
## If you set MAGE_MODE in server config, you must pass the variable into the
## PHP entry point blocks, which are indicated below. You can pass
## it in using:
##
## fastcgi_param  MAGE_MODE $MAGE_MODE;
##
## In production mode, you should uncomment the 'expires' directive in the /static/ location block

root $MAGE_ROOT/pub;

index index.php;
autoindex off;
charset UTF-8;
error_page 404 403 = /errors/404.php;
#add_header "X-UA-Compatible" "IE=Edge";

# Deny access to sensitive files
location /.user.ini {
    deny all;
}

# PHP entry point for setup application
location ~* ^/setup($|/) {
    root $MAGE_ROOT;
    location ~ ^/setup/index.php {
        fastcgi_pass   fastcgi_backend;

        fastcgi_param  PHP_FLAG  "session.auto_start=off \n suhosin.session.cryptua=off";
        fastcgi_param  PHP_VALUE "memory_limit=756M \n max_execution_time=600";
        fastcgi_read_timeout 600s;
        fastcgi_connect_timeout 600s;

        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }

    location ~ ^/setup/(?!pub/). {
        deny all;
    }

    location ~ ^/setup/pub/ {
        add_header X-Frame-Options "SAMEORIGIN";
    }
}

# PHP entry point for update application
location ~* ^/update($|/) {
    root $MAGE_ROOT;

    location ~ ^/update/index.php {
        fastcgi_split_path_info ^(/update/index.php)(/.+)$;
        fastcgi_pass   fastcgi_backend;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        fastcgi_param  PATH_INFO        $fastcgi_path_info;
        include        fastcgi_params;
    }

    # Deny everything but index.php
    location ~ ^/update/(?!pub/). {
        deny all;
    }

    location ~ ^/update/pub/ {
        add_header X-Frame-Options "SAMEORIGIN";
    }
}

#location / {
#    try_files $uri $uri/ /index.php$is_args$args;
#}

location /pub/ {
    location ~ ^/pub/media/(downloadable|customer|import|theme_customization/.*\.xml) {
        deny all;
    }
    alias $MAGE_ROOT/pub/;
    add_header X-Frame-Options "SAMEORIGIN";
}

location /static/ {
    # Uncomment the following line in production mode
    # expires max;

    # Remove signature of the static files that is used to overcome the browser cache
    location ~ ^/static/version {
        rewrite ^/static/(version\d*/)?(.*)$ /static/$2 last;
    }

    location ~* \.(ico|jpg|jpeg|png|gif|svg|js|css|swf|eot|ttf|otf|woff|woff2|json)$ {
        add_header Cache-Control "public";
        add_header X-Frame-Options "SAMEORIGIN";
        expires +1y;

        if (!-f $request_filename) {
            rewrite ^/static/(version\d*/)?(.*)$ /static.php?resource=$2 last;
        }
    }
    location ~* \.(zip|gz|gzip|bz2|csv|xml)$ {
        add_header Cache-Control "no-store";
        add_header X-Frame-Options "SAMEORIGIN";
        expires    off;

        if (!-f $request_filename) {
           rewrite ^/static/(version\d*/)?(.*)$ /static.php?resource=$2 last;
        }
    }
    if (!-f $request_filename) {
        rewrite ^/static/(version\d*/)?(.*)$ /static.php?resource=$2 last;
    }
    add_header X-Frame-Options "SAMEORIGIN";
}

location /media/ {
    try_files $uri $uri/ /get.php$is_args$args;

    location ~ ^/media/theme_customization/.*\.xml {
        deny all;
    }

    location ~* \.(ico|jpg|jpeg|png|gif|svg|js|css|swf|eot|ttf|otf|woff|woff2)$ {
        add_header Cache-Control "public";
        add_header X-Frame-Options "SAMEORIGIN";
        expires +1y;
        try_files $uri $uri/ /get.php$is_args$args;
    }
    location ~* \.(zip|gz|gzip|bz2|csv|xml)$ {
        add_header Cache-Control "no-store";
        add_header X-Frame-Options "SAMEORIGIN";
        expires    off;
        try_files $uri $uri/ /get.php$is_args$args;
    }
    add_header X-Frame-Options "SAMEORIGIN";
}

location /media/customer/ {
    deny all;
}

location /media/downloadable/ {
    deny all;
}

location /media/import/ {
    deny all;
}
location /errors/ {
    location ~* \.xml$ {
        deny all;
    }
}

# PHP entry point for main application
location ~ ^/(index|get|static|errors/report|errors/404|errors/503|health_check)\.php$ {
    try_files $uri =404;
    fastcgi_pass   fastcgi_backend;
    fastcgi_buffers 1024 4k;

    fastcgi_param  PHP_FLAG  "session.auto_start=off \n suhosin.session.cryptua=off";
    fastcgi_param  PHP_VALUE "memory_limit=756M \n max_execution_time=18000";
    fastcgi_read_timeout 600s;
    fastcgi_connect_timeout 600s;

    fastcgi_index  index.php;
    fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
    include        fastcgi_params;
}

gzip on;
gzip_disable "msie6";

gzip_comp_level 6;
gzip_min_length 1100;
gzip_buffers 16 8k;
gzip_proxied any;
gzip_types
    text/plain
    text/css
    text/js
    text/xml
    text/javascript
    application/javascript
    application/x-javascript
    application/json
    application/xml
    application/xml+rss
    image/svg+xml;
gzip_vary on;

# Banned locations (only reached if the earlier PHP entry point regexes don't match)
location ~* (\.php$|\.phtml$|\.htaccess$|\.git) {
    deny all;
}


remove varnish 404 error: Page not found.need remove try_files $uri $uri/ /index.php$is_args$args; in nginx.conf,and open it in nginx.conf.sample
location / {
    try_files $uri $uri/ /index.php$is_args$args;
}