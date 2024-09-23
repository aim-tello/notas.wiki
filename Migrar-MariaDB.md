`docker exec owncloud_mariadb mysqldump --user root --password=owncloud owncloud > /tmp/db.dump`

`docker exec -i owncloud_mariadb mysql --user root --password=owncloud owncloud < /tmp/db.dump`