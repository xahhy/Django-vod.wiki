# Docker Installation
Please follow the instructions in [Docker official documentation website](https://docs.docker.com/)

# Practice
## Wordpress and Mysql
### 1. start application independently
1. **mysql**

Read the official documentation of mysql image: [https://hub.docker.com/_/mysql/](https://hub.docker.com/_/mysql/)
We can run mysql with command bellow:
```bash
docker run --name mysql-wordpress -e MYSQL_ROOT_PASSWORD=my-secret-pw -d -v /home/share/mysql:/var/lib/mysql mysql:5.7
```
> `--name mysql-wordpress` : specified the name of the container running with mysql
>
> `-e MYSQL_ROOT_PASSWORD=my-secret-pw` : set the password of the mysql container
>
> `-d` : run the mysql container background
>
> `-v /home/share/mysql:/var/lib/mysql` : map the host directory with container's directory to store data

2. **wordpress**

Read the official documentation of wordpress image: [https://hub.docker.com/_/wordpress/](https://hub.docker.com/_/wordpress/)

```bash
docker run --name wordpress -d --link mysql-wordpress:mysql wordpress
```
> `--link mysql-wordpress:mysql` : wordpress use a default database container named mysql, link `mysql-wordpress` container with mysql

