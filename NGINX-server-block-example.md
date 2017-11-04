# NGINX vitual block example

 server {

 	listen 80;
 	server_name wifi.guestcompass.nl;
 	return 301  https://wifi.guestcompass.nl/$args;
}


server {

	# SSL configuration
	listen 443 ssl http2 default_server;
	#listen [::]:443 http2  ssl default_server;
	
	#Server name
	server_name wifi.guestcompass.nl www.wifi.guestcompass.nl;
	#server root
        root /var/www/Login-Platform/public;


	ssl on;
	ssl_buffer_size 4k;
	ssl_certificate     <your-path-to>< cert file >;
	ssl_certificate_key <your-path-to>< cert key>;
	ssl_dhparam         <your-path-to>< dhparam >;
	ssl_trusted_certificate <your-path-to>< CA cert >;

	add_header X-Frame-Options "SAMEORIGIN";
	add_header X-XSS-Protection "1; mode=block";
	add_header X-Content-Type-Options "nosniff";


	ssl_session_timeout 10m;
	ssl_session_cache shared:SSL:10m;
	ssl_protocols TLSv1.2;
	ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH !RC4";
	ssl_ecdh_curve secp384r1;
	ssl_prefer_server_ciphers on;
	ssl_stapling on;
	ssl_stapling_verify on;
	ssl_session_tickets on; 
	ssl_session_ticket_key <your-path-to> < ticket key >;


	add_header Strict-Transport-Security "max-age=15768000; includeSubdomains; preload";

	index index.html index.htm index.php;

	charset utf-8;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}


	error_page 404 /index.php;

	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/var/run/php/php7.1-fpm.sock;
		fastcgi_read_timeout 300;
	}


	location ~ /\.(?!well-known).* {
		deny all;
	}

	
	gzip on;
	gzip_static on;
	gzip_comp_level 6;
	gzip_vary on;
	gzip_types text/plain text/css application/json application/x-javascript application/javascript text/xml 
        application/xml application/rss+xml text/javascript image/svg+xml application/vnd.ms-fontobject 
        application/x-font-ttf font/opentype;
	#gzip_http_version   1.1;
	gzip_proxied        expired no-cache no-store private auth;
	client_body_buffer_size 8K;
	client_max_body_size 20m;
	client_body_timeout 10s;
	client_header_buffer_size 1k;
	large_client_header_buffers 2 16k;
	client_header_timeout 5s;

}