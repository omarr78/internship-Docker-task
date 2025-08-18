## Task

* run MariaDB in Docker and connect to it
* create data and then deleted the container
* create a new one, and check the data persists using volumes.

---

## 1. Pull the MariaDB Image

    docker pull mariadb:latest

This downloads the latest MariaDB image from Docker Hub.

---

## 2. Run MariaDB image in a Container 

Using a Named Volume  `-v mariadb_data:/var/lib/mysql`

    docker run -d --name my-mariadb -e MYSQL_ROOT_PASSWORD=12345 -e MYSQL_DATABASE=testdb -e MYSQL_USER=myuser -e MYSQL_PASSWORD=12345 -p 3307:3306 -v mariadb_data:/var/lib/mysql mariadb:latest

---

## 3. Connect to MariaDB 

Using the client inside the container

    docker exec -it my-mariadb mariadb -u root -p

---

## 4. create table and insert some values

    MariaDB [(none)]> USE testdb;
    MariaDB [testdb]> CREATE TABLE person(id INT PRIMARY KEY, name VARCHAR(50));
    MariaDB [testdb]> INSERT INTO person(id,name) VALUES (1,'omar'), (2,'ahmed') , (3,'mohamed');

    MariaDB [testdb]> SELECT * FROM person;
    
    +----+---------+
    | id | name    |
    +----+---------+
    |  1 | omar    |
    |  2 | ahmed   |
    |  3 | mohamed |
    +----+---------+

---

## 5. Stop & remove my current container

    MariaDB [testdb]> exit;
    docker stop my-mariadb  --> stop
    docker rm my-mariadb --> remove the container

---

## 6. list the containers to make sure the container is removed

    C:\Users\user>docker ps
    CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
  
---

## 7. check if the data persists

### Run MariaDB image in a Container

    C:\Users\user>docker run -d --name my-mariadb -e MYSQL_ROOT_PASSWORD=12345 -e MYSQL_DATABASE=testdb -e MYSQL_USER=myuser -e MYSQL_PASSWORD=12345 -p 3307:3306 -v mariadb_data:/var/lib/mysql mariadb:latest
    
    5a6fbd25749ec1b426676e988955a80d7f41e0b3a99bd94bcc77e49c4a11a1ab

### list containers

    C:\Users\user>docker ps
    
    CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS         PORTS                                         NAMES
    5a6fbd25749e   mariadb:latest   "docker-entrypoint.s…"   9 seconds ago   Up 9 seconds   0.0.0.0:3307->3306/tcp, [::]:3307->3306/tcp   my-mariadb

### Connect to MariaDB 

    C:\Users\user>docker exec -it my-mariadb mariadb -u root -p
    Enter password:
    Welcome to the MariaDB monitor.

### Verify data is still there

    MariaDB [(none)]> USE testdb
    
    Database changed
    
    MariaDB [testdb]> SELECT * FROM person;
    
    +----+---------+
    | id | name    |
    +----+---------+
    |  1 | omar    |
    |  2 | ahmed   |
    |  3 | mohamed |
    +----+---------+
    3 rows in set (0.007 sec)
    
