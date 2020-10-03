Welcome to the anime-anthology wiki!

Setup

We use Spring boot with the Lombok plugin and mysql for the DB in a docker container.

Set up the mysql container:
[Get it here](https://hub.docker.com/_/mysql/)

On Windows 10:

Make sure docker is running.

docker pull mysql

docker run -p 3306:3306 --expose 3306 --name sya -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=syadb -e MYSQL_USER=sa -e MYSQL_PASSWORD=secret -d mysql:latest

docker exec -it sya bash

mysql -u root -p

Enter 'secret'

You can now issue mysql commands.

create database syadb; (if it's not already created)

Optional (?)
create user 'dev'@'%' identified by 'secret'; 
grant all on syadb.* to 'dev'@'%'; 

use syadb (we should see that we are now using this db)


When deploying to prod - be sure to revoke permissions to mod the db:
revoke all on syadb.* from 'dev'@'%';
grant select, insert, delete, update on syadb.* to 'dev'@'%';

When doing dev work again, grant permissions.


to start the container once it's not running: docker start <container>


Dump and restore data:
# Backup
docker exec CONTAINER /usr/bin/mysqldump -u root --password=root DATABASE > backup.sql

# Restore
cat backup.sql | docker exec -i CONTAINER /usr/bin/mysql -u root --password=root DATABASE