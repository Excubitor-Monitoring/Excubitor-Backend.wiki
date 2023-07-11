```
server {
    listen 80;
    server_name excubitor.mi.hdm-stuttgart.de;

    location /.well-known/  {
      root /var/www/letsencrypt/.well-known/;
    }

    location / {
      return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name excubitor.mi.hdm-stuttgart.de;

    gzip on;
    gzip_types application/json;

    ssl_certificate /etc/letsencrypt/live/excubitor.mi.hdm-stuttgart.de/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/excubitor.mi.hdm-stuttgart.de/privkey.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:MozSSL:10m;  # about 40000 sessions
    ssl_session_tickets off;

    # modern configuration
    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers off;

    # HSTS (ngx_http_headers_module is required) (63072000 seconds)
    add_header Strict-Transport-Security "max-age=63072000" always;


    location / {
      root /var/www/frontend/;
      index  index.html index.htm;
      try_files $uri $uri/ /index.html;
    }
}
```