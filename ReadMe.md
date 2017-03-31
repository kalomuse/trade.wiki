## 后期工作说明：
- 在send目录下进行外贸网站发送横向扩展

- 将项目接入到相关web网站，要进行管理员登录判定

- 分页类添加

- （可选）建立进程池，当子进程创建时记录创建时间和pid，crond定时搜索数据库，判定运行时间并精准清理闲置进程，当然php-fpm可以限制进程数并自动清理闲置进程，当然没有以上精准

## 技术栈：
- PHP

- Nginx | Apache | IIS

- Mysql

- HTML5

- ECMAScript 5

- Jquery

- Bootstrap

## 目录结构说明：
![](https://github.com/kalomuse/trade/blob/master/dir.png)

## Nginx Rewrite:
```html
index   /client/user/index.php;
location ~ ^/(log|product|widget|base|account|conf) {
    rewrite ^/(log|product|widget|base|account|conf)$ /client/$1/index.php last;
    rewrite ^/(log|product|widget|base|account|conf)/(.*)$ /client/$1/$2 last;
}   
```
## php-fpm或者php-cgi配置:
- 进行相关进程数量限制
