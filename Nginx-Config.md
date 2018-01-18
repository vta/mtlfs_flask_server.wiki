At /etc/nginx
```
user  ec2-user;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

        ssl_session_cache   shared:SSL:10m;
        ssl_session_timeout 10m;

        server {
        listen 80 default_server;
        listen [::]:80 default_server;
        server_name mtlfs.vta.org;
        return 301 https://$server_name$request_uri;
        }


        server {
        listen 443 default_server ssl;
        server_name     mtlfs.vta.org;
        ssl_certificate         /etc/nginx/ssl/chained_star.vta.org.crt;
        ssl_certificate_key     /etc/nginx/ssl/keyStore.pem;
        keepalive_timeout       70;

                                                                     20,5          Top
        ssl_session_cache   shared:SSL:10m;
        ssl_session_timeout 10m;

        server {
        listen 80 default_server;
        listen [::]:80 default_server;
        server_name mtlfs.vta.org;
        return 301 https://$server_name$request_uri;
        }


        server {
        listen 443 default_server ssl;
        server_name     mtlfs.vta.org;
        ssl_certificate         /etc/nginx/ssl/chained_star.vta.org.crt;
        ssl_certificate_key     /etc/nginx/ssl/keyStore.pem;
        keepalive_timeout       70;

        access_log      /var/log/nginx/access.log;
        error_log      /var/log/nginx/error.log;

                location / {
                        proxy_pass http://0.0.0.0:8000;

                }
        }
}
```