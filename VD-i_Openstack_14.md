# VD-i

## VD-i 인프라 구성도

![](media/image37.png)


## VD-i 데이터 흐름도

![](media/image38.png)

## 사전 작업


## VD-i 인프라 구축

### VD-i 브로커

#### 운영체계
-  **20.04로 했어야………………**
-  OS : Ubuntu 18.04.5 LTS
-  Kernel : 4.15.0-176-generic

#### 필수 패키지 설치
-  apt install -y nginx haproxy

#### Debian 패키지로 설치하기
-  nginx / mbroker / vsmgmt 를 모두 설치하는 Debian 패키지 제작

   `debian -i vdi-broker-1.0.1-0.deb`


#### Nginx 설정
-  3.2. VD-i 데이터 흐름도에 따라 Nginx upstream을 구성합니다

##### Config 파일
\# /etc/hosts

\# /etc/nginx
-       nginx.conf

\# /etc/nginx/conf.d
-       00-external-upstreams.conf
-       02-web-servers.conf

\# /etc/nginx/modules-enabled
-       01-stream-js.conf
-       02-stream-servers.conf


**# /etc/nginx/nginx.conf**

```
user  nginx;
worker_processes  auto;
error_log  /var/log/nginx/error.log error;

#error_log  off;
pid        /var/run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
events {
    worker_connections  1024;
}

http {
    client_max_body_size 1000m;
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  /var/log/nginx/access.log  main;
    access_log off;
    sendfile        on;

    #tcp_nopush     on;
    keepalive_timeout  65;
    add_header Strict-Transport-Security "max-age=63072000" always;

    #gzip  on;
    include /etc/nginx/conf.d/*.conf;
    server_tokens off;
}
```

**#/etc/nginx/conf.d/00-external-upstreams.conf**
```
upstream prometheus-openstack {
    server controller:3001;
}

upstream prometheus-vd {
    server prom-vd:3001;
}
```


**#/etc/nginx/conf.d/02-web-servers.conf**
```
#upstream ntlm_backend {
#    server 127.0.0.1:8000;
#    ntlm;
#}

upstream ap_backend {
    server 127.0.0.1:8000;
}

server {
    listen 127.0.0.1:7080 proxy_protocol;
    location / {
        proxy_pass http://127.0.0.1:9080;
        proxy_set_header x-forwarded-for $proxy_protocol_addr;
    }
}

server {
    listen 127.0.0.1:9080 proxy_protocol;
        server_name _;

    proxy_headers_hash_max_size 2048;
    proxy_headers_hash_bucket_size 128;

    location /static {
                proxy_pass http://ap_backend/api;
    }

#    location /portal/api/auth/ntlm {
#        proxy_pass http://ntlm_backend;
#               proxy_set_header X-Forwarded-For $proxy_protocol_addr;
#        proxy_buffering off;
#        proxy_http_version 1.1;
#        proxy_set_header Connection "";
#    }

    location ~ ^/$ {
        return 301 https://svdi.somansa.com/portal;
    }

    location / {
        proxy_pass http://ap_backend;
        proxy_set_header X-Forwarded-For $proxy_protocol_addr;
        limit_except GET POST PUT PATCH {
               deny all;
        }
    }

    location /prom-cloud {
        proxy_pass http://prometheus-openstack;
        proxy_redirect   off;
    }

    location /prom-vd {
        proxy_pass http://prometheus-vd;
        proxy_redirect   off;
    }
}
```


   **#/etc/nginx/modules-enabled/01-stream-js.conf**
```
load_module modules/ngx_stream_js_module.so;
```

   **#/etc/nginx/modules-enabled/02-stream-servers.conf**
```
stream {
        js_import "/somansa/mbroker/share/nginx-examples/mbrk.js";
        js_set $upstream mbrk.upstream_type;
        js_set $proxy_on mbrk.proxy_protocol_required;

        # mbroker backend
        upstream mbrkback
        {
                # use ip and port for mbroker service
                server 127.0.0.1:7789;
        }

        # webserver backend
        upstream httpback
        {
                # use local nginx for serving http
                server 127.0.0.1:9080;
        }

        upstream tlsback
        {
                # use local nginx for serving https
                server 127.0.0.1:7443;
        }

        upstream proxyback
        {
                # use local nginx for serving http/https proxy
                server 127.0.0.1:7080;
        }

    # default AUTO frontend
        server {
                listen 80;
                listen 443;

                # detect mbrk before nginx core
                js_preread mbrk.detect_mbrk;

				proxy_connect_timeout 1s;
                proxy_pass $upstream;
                proxy_protocol on;
        }

    # proxyfied AUTO frontend
        server {
                listen 90 proxy_protocol;
                set_real_ip_from 0.0.0.0/0;

				# detect mbrk before nginx core
                js_preread mbrk.detect_mbrk;

                proxy_connect_timeout 1s;
                proxy_pass $upstream;
                proxy_protocol on;
        }

    # TLS/SSL frontend
    server {
        listen 127.0.0.1:7443 ssl proxy_protocol;
        set_real_ip_from 0.0.0.0/0;

        ssl_certificate     /etc/nginx/ssl/ssl.pem;
        ssl_certificate_key /etc/nginx/ssl/ssl.key;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;

        #add_header Strict-Transport-Security "max-age=63072000" always;

        js_preread mbrk.detect_mbrk;

        proxy_connect_timeout 1s;
        proxy_pass $upstream;
        proxy_protocol on;
    }

    # MBRK frontend
    server {
        listen 127.0.0.1:7789 proxy_protocol;
        proxy_connect_timeout 5s;
        proxy_pass 127.0.0.1:9789;
    }
}
```

#### HAProxy 설정
-  Galera Cluster의 WSREP Deadlock 을 회피하기 위해 하나의 DB로만 억세스하기 위해 사용

   **\# /etc/haproxy/haproxy.cfg**
```
global
        log 127.0.0.1   local2
        maxconn 1024
        user root
        group root
        daemon
        stats socket /var/run/haproxy.sock mode 600 level admin
defaults
    log                     global
    mode                    tcp
    option                  dontlognull
    option                  tcp-smart-accept
    option                  tcp-smart-connect
    option                  redispatch
    retries                 3
    timeout connect         10s
    timeout client          480m
    timeout server          480m
frontend mysql_cluster_frontend
    bind *:3306
    mode tcp
    option tcplog
    default_backend galera_cluster_backend
backend galera_cluster_backend
    mode tcp
    option tcpka
    balance leastconn
    server VD-i_MariaDB-1 10.104.72.7:3306  check weight 1
    server VD-i_MariaDB-2 10.104.72.8:3306  check backup
    server VD-i_MariaDB-3 10.104.72.9:3306  check backup
listen stats
        bind *:9000
        mode http
        log global
        stats enable
        stats refresh 5s
        stats uri /stats
        stats realm HAProxy\ Statistics
        stats auth admin:myPassword!
        stats admin if TRUE
```


#### Mbroker 설치

**\# /somansa/mbroker/share/nginx-examples/mbrk.js**
```
var is_mbrk = 0;
var is_tls = 0;
var is_proxy = 0;

function detect_mbrk(s) {
    s.on('upload', function (data, flags) {
        if(data.startsWith('MBRK') == true)
        {
            is_mbrk = 1;
        }

		if(data.startsWith('\x05\x01') == true)
        {
            is_mbrk = 1;
        }

		if(data.startsWith('\x05\x02') == true)
        {
            is_mbrk = 1;
        }

		if(data.startsWith('\x16\x03') == true)
        {
            is_tls = 1;
        }

        if(data.startsWith('GET http') == true)
        {
            is_proxy = 1;
        }

        if(data.startsWith('POST http') == true)
        {
            is_proxy = 1;
        }

        if(data.startsWith('CONNECT ') == true)
        {
            is_proxy = 1;
        }

        if (data.length || flags.last)
        {
            s.done();
        }
     });
 }

 function upstream_type(s) {
    if(is_mbrk == 1)
    {
        return "mbrkback";
    }

    if(is_tls == true)
    {
        return "tlsback";
    }

    if(is_proxy == true)
    {
        return "proxyback";
    }

    return "httpback";
}

export default {detect_mbrk, upstream_type}
```

#### VSMGMT 설치


### VD-i MariaDB
#### 운영체계

### VD-i VSMetric
