```
   http { 
      ... 
      server{   
         ...
         location / {
            root   /path/to/code/fnlf-client;
            index  index.html index.htm;
         } 
         location /api {
            proxy_pass https://api.server.url.no;
         }
       ...
       }
      ... 
   }
```