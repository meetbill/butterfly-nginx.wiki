Welcome to the butterfly_nginx wiki!
> nginx docker
```
docker pull nginx

配置文件：/etc/nginx/nginx.conf
静态文件目录：/usr/share/nginx/html

```

> Dockerfile
```
# https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/Dockerfile
FROM nginx:latest

ENV REFRESHED_AT 2019-12-11

COPY ./webroot/nginx.conf /etc/nginx/conf.d/default.conf
COPY ./webroot/static /usr/share/nginx/html/static
COPY ./webroot/templates /usr/share/nginx/html/templates

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```