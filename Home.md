Welcome to the Proximity wiki!

# Deployment config

There is pre-configured MariaDB data source expected

## Start DB

use docker to start mariadb

`docker run --name proximity-db -p 3306:3306 -e MYSQL_ROOT_PASSWORD=secret -d mariadb`

connect to the DB

`docker exec -it proximity-db mysql -uroot -p`

## init the DB

```sql
CREATE DATABASE ProximityDB;
CREATE USER 'proximity' IDENTIFIED BY 'pass';
GRANT ALL ON ProximityDB.* TO 'proximity';
FLUSH PRIVILEGES;
```

Switch to ProximityDB
`use ProximityDB`

Run the script provided in `schemas/database.sql` to initialize the schema.

## Configure datasource

figure out the IP
`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' proximity-db`

Use the IP in server.xml and in attempts for connection. Remote connection:
`mysql -u proximity -h 172.18.0.2 -p`

define datasource in app server - for Tomcat add following to GlobalNamingResources in tomcat/conf/server.xml

```xml
<Resource name="jdbc/ProximityDB" 
      global="jdbc/ProximityDB" 
      auth="Container" 
      type="javax.sql.DataSource" 
      driverClassName="org.mariadb.jdbc.Driver" 
      url="jdbc:mariadb://<the IP of DB container>:3306/ProximityDB" 
      username="proximity" 
      password="pass" 
      
      maxActive="100" 
      maxIdle="20" 
      minIdle="5" 
      maxWait="10000"/>
```

add following to context.xml

```xml
<ResourceLink name="jdbc/ProximityDB"
              global="jdbc/ProximityDB"
              auth="Container"
              type="javax.sql.DataSource" />
```

## Start up DFMS node

Make sure you have SSH configured for your github account

```bash
git clone git@github.com:proximax-storage/go-xpx-dfms.git
cd go-xpx-dfms
docker run --rm -i -t -v "$PWD":/usr/src/myapp -v ~/.ssh:/root/.ssh -w /usr/src/myapp golang:1.14 bash
> apt-get update && apt-get -y install sudo libssl-dev libxml2-dev libcurl4-openssl-dev && ./install.sh
```