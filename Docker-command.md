Docker-compose start

Docker-compose stop

docker ps  -a 

docker ps --filter "status=exited"

locate docker-compose.yml

sudo reboot


Clean Sentry On-Premise Database
https://dev.to/nixon1333/clean-sentry-database-on-premise-28b
	
htop

free -h

df -h
docker stats

start all countainer : `sudo docker start $(docker ps -a -q)`


 du -sh /var/lib/pgsql/11/data/

/var/lib/postgresql/10.14/main/archive


`systemctl list-units|grep postgresql`
`service postgresql-10.service restart`
`systemctl status postgresql-10.service`
`sudo su - postgres`. `psql`

https://dba.stackexchange.com/questions/196931/how-to-restart-postgresql-server-under-centos-7

https://severalnines.com/database-blog/my-postgresql-database-out-disk-space

showErorrs: `journalctl -xe`

 `ls -lh`


https://www.claudiokuenzler.com/blog/740/automatically-cleaning-up-archived-wal-files-on-postgresql
`/var/lib/postgresql/10.14/main/archive`