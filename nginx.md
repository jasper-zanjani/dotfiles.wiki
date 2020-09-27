```sh
nginx -s stop
nginx -s start
nginx restart
```

NGINX config files are composed of **simple directives** contained in **block directives**. Block directives which contain other block directives are referred to as **contexts**.
```
http {
  server {
    listen 8080;
  }
}
```

