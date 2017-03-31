技术栈：
- PHP

- Nginx

- HTML5

- ECMAScript 5

- Jquery

- Bootstrap

目录结构说明：
![](https://github.com/kalomuse/trade/blob/master/dir.png)

Nginx Rewrite:

index   /client/user/index.php;
location ~ ^/(log|product|widget|base|account|conf) {
        rewrite ^/(log|product|widget|base|account|conf)$ /client/$1/index.php last;
        rewrite ^/(log|product|widget|base|account|conf)/(.*)$ /client/$1/$2 last;
    }   