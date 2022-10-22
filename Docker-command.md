Start or Run docxker compose: `Docker-compose start/stop`

Docker countainers : `docker ps -a` 

Docker status : `docker stats`

Chack existed countainers : `docker ps --filter "status=exited"`

Find docker compose : `locate docker-compose.yml`

Start all countainers : `sudo docker start $(docker ps -a -q)`


Reboot: `sudo reboot`
	
Process: `htop`

Ram : `free -h`

Storage : `df -h`

Clean Sentry On-Premise Database
https://dev.to/nixon1333/clean-sentry-database-on-premise-28b


Get db service : `systemctl list-units|grep postgresql`

Restart db : `service postgresql-10.service restart`

Check db sataus: `systemctl status postgresql-10.service`

Enter into db : `sudo su - postgres` -> `psql`

Check apache status: `sudo systemctl status apache2`

https://dba.stackexchange.com/questions/196931/how-to-restart-postgresql-server-under-centos-7

https://severalnines.com/database-blog/my-postgresql-database-out-disk-space

showErorrs: `journalctl -xe`

Files size : `ls -lh`

https://www.claudiokuenzler.com/blog/740/automatically-cleaning-up-archived-wal-files-on-postgresql

Slave file archive : `/var/lib/postgresql/10.14/main/archive`

 `du -sh /var/lib/pgsql/11/data/`
 