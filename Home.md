**php版本貌似只支持到5.6~7.2**

## 站点配置文件示范

```
echo "server {
	listen 80;
	listen [::]:80;
	server_name example.com;
	root /var/www/example.com/public;
	index index.html index.htm index.php;
	#return 301 https://$server_name$request_uri;
	#thinkphp伪静态
	location / {
		if (!-e $request_filename){
			rewrite  ^(.*)$  /index.php?s=$1  last;   break;
		}
	}
	#php
	location ~ \.php$ {
	include snippets/fastcgi-php.conf;
	fastcgi_pass unix:/run/php/php7.3-fpm.sock;
	}
}
server {
	listen 443 ssl http2;
	listen [::]:443 ssl http2;
	server_name example.com;
	root /var/www/example.com/public;
	index index.html index.htm index.php;
	#thinkphp伪静态
	location / {
		if (!-e $request_filename){
			rewrite  ^(.*)$  /index.php?s=$1  last;   break;
		}
	}
	#SSL_https
    ssl on;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_certificate      /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key  /etc/letsencrypt/live/example.com/privkey.pem;  
    ssl_ciphers EECDH+CHACHA20:EECDH+CHACHA20-draft:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;
	#php
	location ~ \.php$ {
	include snippets/fastcgi-php.conf;
	fastcgi_pass unix:/run/php/php7.3-fpm.sock;
	}
}" > /etc/nginx/sites-available/example.com
```

## 修改成自己的域名

```
sed -i 's/example.com/这里改成自己的域名例如a.com/' /etc/nginx/sites-available/example.com
```