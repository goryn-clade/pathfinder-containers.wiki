General Upgrade Instructions:

1. Backup your database. 
```shell
docker-compose down
  docker-compose up -d pfdb
  docker-compose exec pfdb sh -c "exec mysqldump pf -uroot -p\${MYSQL_ROOT_PASSWORD}" | gzip > /tmp/pathfinder_database_$(date +%F_%H-%M-%S).sql.gz
```