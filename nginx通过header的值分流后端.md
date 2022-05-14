```
server {  
        listen 80;  
        charset utf-8;  
        underscores_in_headers on;  
        location / {  
            root    html;  
            index index.html index.htm;   
            if ($http_hospitalId = "9090") {  
                proxy_pass http://127.0.0.1:8080; 
            } 
            if ($http_hospitalId = "30000") {  
                proxy_pass http://192.168.53.10:8080; 
            }  
        }  
    } 
```