设置和服务一同启动
1.systemcel enable nginx.service 
2.nano /lib/systemd/system/nginx.service
[unit]
Description=nginx
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/nginx/sbin/nginx
ExecReload=/usr/local/nginx/bin/nginx -s reload

ExecStop=/usr/local/nginx/sbin/nginx -s quit
PrivateTmp=true

[Install]
WantedBy=multi-user.target

3.systemctl enable nginx.server
