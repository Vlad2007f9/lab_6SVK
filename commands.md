Лабораторна 6:


 sudo docker build -t lab6-python-check ./python_app
[+] Building 7.1s (11/11) FINISHED                                                                                                                                                                docker:default
 => [internal] load build definition from Dockerfile                                                                                                                                                        0.0s
 => => transferring dockerfile: 257B                                                                                                                                                                        0.0s
 => [internal] load metadata for docker.io/library/python:3.13-slim                                                                                                                                         1.4s
 => [auth] library/python:pull token for registry-1.docker.io                                                                                                                                               0.0s
 => [internal] load .dockerignore                                                                                                                                                                           0.0s
 => => transferring context: 2B                                                                                                                                                                             0.0s
 => [1/5] FROM docker.io/library/python:3.13-slim@sha256:8ecf205d1da0963036b80808e1d91b2a92c6eb305ecf9e663b5b4934e33d0f1f                                                                                   2.6s
 => => resolve docker.io/library/python:3.13-slim@sha256:8ecf205d1da0963036b80808e1d91b2a92c6eb305ecf9e663b5b4934e33d0f1f                                                                                   0.0s
 => => sha256:6412bac4b93d3440bb6a5fd6d6c1cef7f3c61cbede27e3b9f32937480ceaad42 11.93MB / 11.93MB                                                                                                            0.6s
 => => sha256:44740977dfa3d34a6f7cd431e351d7c1b9e4db04e8ae10c500ecc517ebeb90d7 1.25MB / 1.25MB                                                                                                              0.6s
 => => sha256:4eff9693f1435b414630d37beac9b4d9a344001ea5021e198783314a590da22a 249B / 249B                                                                                                                  0.5s
 => => sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b 29.93MB / 29.93MB                                                                                                            1.6s
 => => extracting sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b                                                                                                                   0.5s
 => => extracting sha256:44740977dfa3d34a6f7cd431e351d7c1b9e4db04e8ae10c500ecc517ebeb90d7                                                                                                                   0.1s
 => => extracting sha256:6412bac4b93d3440bb6a5fd6d6c1cef7f3c61cbede27e3b9f32937480ceaad42                                                                                                                   0.2s
 => => extracting sha256:4eff9693f1435b414630d37beac9b4d9a344001ea5021e198783314a590da22a                                                                                                                   0.0s
 => [internal] load build context                                                                                                                                                                           0.1s
 => => transferring context: 1.21kB                                                                                                                                                                         0.0s
 => [2/5] WORKDIR /app                                                                                                                                                                                      0.2s
 => [3/5] COPY requirements.txt .                                                                                                                                                                           0.1s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt                                                                                                                                                2.1s
 => [5/5] COPY . .                                                                                                                                                                                          0.0s
 => exporting to image                                                                                                                                                                                      0.6s
 => => exporting layers                                                                                                                                                                                     0.4s
 => => exporting manifest sha256:ea6d5d4302af0b51184a6931d69cacf101fbfaaa4fecd2fa1263f8bfd8b7bbb9                                                                                                           0.0s
 => => exporting config sha256:673ee27f26c94a9f7e4ea57927944157e55fbbeb676a895a5f3d754da6eec73d                                                                                                             0.0s
 => => exporting attestation manifest sha256:0a6595b7fac79a15f0626f41916d7a1ec82b7d0311c40a138dd503af86603509                                                                                               0.0s
 => => exporting manifest list sha256:0d5038910b01689278afd986c038eb5fd50e81b6f53c5ab13dcfd9030e1fa371                                                                                                      0.0s
 => => naming to docker.io/library/lab6-python-check:latest                                                                                                                                                 0.0s
 => => unpacking to docker.io/library/lab6-python-check:latest

sudo docker run -d --rm --name lab6-python-check -p 127.0.0.1:5050:5000 lab6-python-check
8c9d95684895ffb2d8b0be560e56c173d1691e8dd2398ef55257f29a323a3b14

sudo curl http://127.0.0.1:5050/articles
[{"description":"This is a short description of the first article.","image":"https://picsum.photos/id/1/300/200","title":"First Article"},{"description":"This is a short description of the second article.","image":"https://picsum.photos/id/11/300/200","title":"Second Article"},{"description":"This is a short description of the third article.","image":"https://picsum.photos/id/20/300/200","title":"Third Article"}]

sudo docker image rm lab6-python-check
Untagged: lab6-python-check:latest
Deleted: sha256:0d5038910b01689278afd986c038eb5fd50e81b6f53c5ab13dcfd9030e1fa371


sudo docker compose config
[sudo: authenticate] Password:
name: lab6
services:
  certboot:
    command:
      - 602CERT_GEN_COMMAND
    entrypoint:
      - /bin/sh
      - -c
    environment:
      CERT_GEN_COMMAND: openssl req -x509 -nodes -newkey rsa:2048 -days 365 -subj
        /CN=docker-compose.loc -addext subjectAltName=DNS:docker-compose.loc -keyout
        /certs/server.key -out /certs/server.crt
    image: alpine/openssl:3.5.9
    networks:
      default: null
    volumes:
      - type: volume
        source: certs
        target: /certs
        volume: {}
  frontend-build:
    command:
      - npm
      - run
      - build:all
    environment:
      VITE_ARTICLES_URL: https://docker-compose.loc/api/articles
      VITE_USERS_URL: https://docker-compose.loc/api/users
    image: node:24-alpine
    networks:
      default: null
    volumes:
      - type: bind
        source: /mnt/c/Users/Admin/Projects/lab_6SVK/lab6/frontend
        target: /app
        bind: {}
      - type: volume
        source: frontend-node-modules
        target: /app/node_modules
        volume: {}
      - type: volume
        source: frontend-dist
        target: /app/dist
        volume: {}
    working_dir: /app
networks:
  default:
    name: lab6_default
volumes:
  certs:
    name: lab6_certs
  frontend-dist:
    name: lab6_frontend-dist
  frontend-node-modules:
    name: lab6_frontend-node-modules

sudo docker compose up certboot frontend-build
[+] up 16/16
 ✔ Image alpine/openssl:3.5.9        Pulled                                                                                                                                                                  3.1s
 ✔ Image node:24-alpine              Pulled                                                                                                                                                                  4.7s
 ✔ Volume lab6_frontend-node-modules Created                                                                                                                                                                 0.0s
 ✔ Network lab6_default              Created                                                                                                                                                                 0.0s
 ✔ Volume lab6_certs                 Created                                                                                                                                                                 0.0s
 ✔ Volume lab6_frontend-dist         Created                                                                                                                                                                 0.0s
 ✔ Container lab6-frontend-build-1   Created                                                                                                                                                                 0.3s
 ✔ Container lab6-certboot-1         Created                                                                                                                                                                 0.3s
Attaching to certboot-1, frontend-build-1
certboot-1  | ........+...+...+++++++++++++++++++++++++++++++++++++++*..........+..................+....+.........+++++++++++++++++++++++++++++++++++++++*..+.+...+...+...+..+...+......++++++
certboot-1  | ....+.........+.....+.+....................+.+..+.+.....+.......+...+..............+.......+.....+.........+.........+...+....+.........+.....+.+......+++++++++++++++++++++++++++++++++++++++*........+...+...+...........+................+++++++++++++++++++++++++++++++++++++++*..........+...+.+.....+...............+...............+.+......+.....+...+.......+..+.+..+....+........+...+....+......+.........+......+..+.+...........+.+...+..............+...+..........+...+..+............+.......+...+.....+.+..+....+...+...+.....+.......+..+.........+..........+.....+.+.....+.+..+...+.............+..+..........+.................+.+.....+....+...+..+...+.............+......+.....+......+...+....+............+.....+......+...+....+..+.+.....+.......+...........+....+...+...+..+...+.+...+..+.....................+..........+.........+.........+...........+.+..+...............+...+............+.+.....+.+...+...+..+.......+.....+.+............+.....+...+...+............+.........+.............+...........+..........+.........+...+........+.......+...+..+....+...+...+.....+...+......+......+...+.........+.+..+....+.....+..........+...+...+..+......+......+.+.........+.....+....+..+.......+...+..+......++++++
certboot-1  | -----
certboot-1 exited with code 0
frontend-build-1  |
frontend-build-1  | > lab6-frontend@1.0.0 build:all
frontend-build-1  | > npm ci && npm run build
frontend-build-1  |
frontend-build-1  |
frontend-build-1  | added 35 packages, and audited 36 packages in 991ms
frontend-build-1  |
frontend-build-1  | 9 packages are looking for funding
frontend-build-1  |   run lab6 for details
frontend-build-1  |
frontend-build-1  | found 0 vulnerabilities
frontend-build-1  |
frontend-build-1  | > lab6-frontend@1.0.0 build
frontend-build-1  | > vite build
frontend-build-1  |
frontend-build-1  | vite v8.3.8 building client environment for production...
frontend-build-1  | transforming...
frontend-build-1  | ✓ 13 modules transformed.
frontend-build-1  | rendering chunks...
frontend-build-1  | computing gzip size...
frontend-build-1  | dist/index.html                  0.53 kB │ gzip:  0.36 kB
frontend-build-1  | dist/assets/index-DKRQ_aNw.css   0.03 kB │ gzip:  0.05 kB
frontend-build-1  | dist/assets/index-CM_fCvfA.js   65.96 kB │ gzip: 25.93 kB
frontend-build-1  |
frontend-build-1  | ✓ built in 130ms
frontend-build-1  | npm notice
frontend-build-1  | npm notice New major version of npm available! 11.21.3 -> 12.2.3
frontend-build-1  | npm notice Changelog: https://github.com/npm/cli/releases/tag/v12.2.3
frontend-build-1  | npm notice To update run: npm install -g npm@12.2.3
frontend-build-1  | npm notice
frontend-build-1 exited with code 0

sudo docker compose ps --all
NAME                    IMAGE                  COMMAND                  SERVICE          CREATED          STATUS                      PORTS
lab6-certboot-1         alpine/openssl:3.5.9   "/bin/sh -c …"   certboot         30 seconds ago   Exited (0) 29 seconds ago
lab6-frontend-build-1   node:24-alpine         "docker-entrypoint.s…"   frontend-build   30 seconds ago   Exited (0) 27 seconds ago

sudo docker run --rm -v lab6_certs:/data alpine:3.22 ls -l /data
Unable to find image 'alpine:3.22' locally
3.22: Pulling from library/alpine
710f3da1112f: Pull complete
41efde5237a6: Download complete
f270d3a86df5: Download complete
Digest: sha256:49340b346798875b5592e5d420241f2f9cfba5f47e62ebb1446a1b34734e898f
Status: Downloaded newer image for alpine:3.22
total 8
-rw-r--r--    1 root     root          1180 Dec 29 03:01 server.crt
-rw-------    1 root     root          1704 Dec 29 03:01 server.key

sudo docker run --rm -v lab6_frontend-dist:/data alpine:3.22 ls -l /data
total 16
drwxr-xr-x    2 root     root          4096 Dec 29 03:01 assets
-rwxrwxrwx    1 1000     1000          4286 Dec 29 03:01 favicon.ico
-rw-r--r--    1 root     root           533 Dec 29 03:01 index.html

web:
    configs:
      - source: nginx_conf
        target: /etc/nginx/conf.d/default.conf
    depends_on:
      certboot:
        condition: service_completed_successfully
        required: true
      frontend-build:
        condition: service_completed_successfully
        required: true
      php-app:
        condition: service_started
        required: true
      python-app:
        condition: service_started
        required: true
    image: nginx:1.28-alpine
    networks:
      front: null
    ports:
      - mode: ingress
        target: 80
        published: "80"
        protocol: tcp
      - mode: ingress
        target: 443
        published: "443"
        protocol: tcp
    volumes:
      - type: volume
        source: certs
        target: /etc/nginx/certs
        read_only: true
        volume: {}
      - type: volume
        source: frontend-dist
        target: /usr/share/nginx/html
        read_only: true
        volume: {}
networks:
  back:
    name: lab6_back
  default:
    name: lab6_default
  front:
    name: lab6_front
volumes:
  certs:
    name: lab6_certs
  db-data:
    name: lab6_db-data
  frontend-dist:
    name: lab6_frontend-dist
  frontend-node-modules:
    name: lab6_frontend-node-modules
configs:
  nginx_conf:
    name: lab6_nginx_conf
    file: /mnt/c/Users/Admin/Projects/lab_6SVK/lab6/nginx/nginx.conf

 sudo docker compose up -d --build
[+] up 11/11
 ✔ Image nginx:1.28-alpine Pulled                                                                                                                                                                            3.4s
[+] Building 1.1s (13/13) FINISHED
 => [internal] load local bake definitions                                                                                                                                                                  0.0s
 => => reading from stdin 566B                                                                                                                                                                              0.0s
 => [internal] load build definition from Dockerfile                                                                                                                                                        0.0s
 => => transferring dockerfile: 257B                                                                                                                                                                        0.0s
 => [internal] load metadata for docker.io/library/python:3.13-slim                                                                                                                                         0.8s
 => [auth] library/python:pull token for registry-1.docker.io                                                                                                                                               0.0s
 => [internal] load .dockerignore                                                                                                                                                                           0.0s
 => => transferring context: 2B                                                                                                                                                                             0.0s
 => [1/5] FROM docker.io/library/python:3.13-slim@sha256:8ecf205d1da0963036b80808e1d91b2a92c6eb305ecf9e663b5b4934e33d0f1f                                                                                   0.0s
 => => resolve docker.io/library/python:3.13-slim@sha256:8ecf205d1da0963036b80808e1d91b2a92c6eb305ecf9e663b5b4934e33d0f1f                                                                                   0.0s
 => [internal] load build context                                                                                                                                                                           0.0s
 => => transferring context: 122B                                                                                                                                                                           0.0s
 => CACHED [2/5] WORKDIR /app                                                                                                                                                                               0.0s
 => CACHED [3/5] COPY requirements.txt .                                                                                                                                                                    0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                                                                                                                                         0.0s
 => CACHED [5/5] COPY . .                                                                                                                                                                                   0.0s
 => exporting to image                                                                                                                                                                                      0.1s
 => => exporting layers                                                                                                                                                                                     0.0s
 => => exporting manifest sha256:e1606d7ed68bbf669d652d03ceaccae824aeebad9e1a3a02e3763b32fffe6da2                                                                                                           0.0s
 => => exporting config sha256:f50946632c7ca6092569fbf77cb78934e84e578ebd98a5510b85b0f27966b710                                                                                                             0.0s
 => => exporting attestation manifest sha256:8769787d24bcd87f9c9f63b16433b131621449c4caa0976277d2424a25487cf6                                                                                               0.0s
 => => exporting manifest list sha256:c216b3f558e9ca85cb04487c5b0b8b0263c08ab8633df2d985446a439e38b259                                                                                                      0.0s
 => => naming to docker.io/library/lab6-python-app:latest                                                                                                                                                   0.0s
[+] up 21/21king to docker.io/library/lab6-python-app:latest                                                                                                                                                0.0s
 ✔ Image nginx:1.28-alpine         Pulled                                                                                                                                                                    3.4s
 ✔ Image lab6-python-app           Built                                                                                                                                                                     1.2s
 ✔ Network lab6_front              Created                                                                                                                                                                   0.1s
 ✔ Network lab6_back               Created                                                                                                                                                                   0.0s
 ✔ Network lab6_default            Created                                                                                                                                                                   0.0s
 ✔ Container lab6-frontend-build-1 Exited                                                                                                                                                                    7.0s
 ✔ Container lab6-certboot-1       Exited                                                                                                                                                                    7.0s
 ✔ Container lab6-mysql-1          Healthy                                                                                                                                                                   6.3s
 ✔ Container lab6-python-app-1     Started                                                                                                                                                                   0.4s
 ✔ Container lab6-php-app-1        Started                                                                                                                                                                   6.3s
 ✔ Container lab6-web-1            Started

sudo docker compose ps --all
NAME                    IMAGE                      COMMAND                  SERVICE          CREATED          STATUS                     PORTS
lab6-certboot-1         alpine/openssl:3.5.9       "/bin/sh -c …"   certboot         11 seconds ago   Exited (0) 9 seconds ago
lab6-frontend-build-1   node:24-alpine             "docker-entrypoint.s…"   frontend-build   11 seconds ago   Exited (0) 6 seconds ago
lab6-mysql-1            mysql:8.4                  "docker-entrypoint.s…"   mysql            11 seconds ago   Up 9 seconds (healthy)     3306/tcp, 33060/tcp
lab6-php-app-1          webdevops/php-apache:8.4   "/entrypoint supervi…"   php-app          10 seconds ago   Up 4 seconds               80/tcp, 443/tcp, 9000/tcp
lab6-python-app-1       lab6-python-app            "flask run --host 0.…"   python-app       11 seconds ago   Up 9 seconds               5000/tcp
lab6-web-1              nginx:1.28-alpine          "/docker-entrypoint.…"   web              10 seconds ago   Up 3 seconds               0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp

sudo docker compose exec web getent hosts mysql; echo "код завершення:0" 
код завершення:
2

sudo docker compose exec php-app getent hosts mysql
172.19.0.2      mysql

 sudo docker compose ps
NAME                IMAGE                      COMMAND                  SERVICE      CREATED             STATUS                       PORTS
lab6-mysql-1        mysql:8.4                  "docker-entrypoint.s…"   mysql        About an hour ago   Up About an hour (healthy)   3306/tcp, 33060/tcp
lab6-php-app-1      webdevops/php-apache:8.4   "/entrypoint supervi…"   php-app      About an hour ago   Up About an hour             80/tcp, 443/tcp, 9000/tcp
lab6-python-app-1   lab6-python-app            "flask run --host 0.…"   python-app   About an hour ago   Up About an hour             5000/tcp
lab6-web-1          nginx:1.28-alpine          "/docker-entrypoint.…"   web          About an hour ago   Up About an hour             0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp

sudo docker compose exec mysql mysql -u app -p mydb
Enter password:
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 938
Server version: 8.4.13 MySQL Community Server - GPL

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> INSERT INTO users (username, email) VALUES ('lab6-test', 'test@example.com');
Query OK, 1 row affected (0.03 sec)

mysql> SELECT id, username, email FROM users;
+----+------------+------------------------+
| id | username   | email                  |
+----+------------+------------------------+
|  1 | johndoe    | johndoe@example.com    |
|  2 | janedoe    | janedoe@example.com    |
|  3 | bobsmith   | bobsmith@example.com   |
|  4 | alicesmith | alicesmith@example.com |
|  5 | nesterenko | nesterenko@example.com |
|  6 | lab6-test  | test@example.com       |
+----+------------+------------------------+
6 rows in set (0.00 sec)

mysql> exit
Bye

sudo docker compose down
[+] down 9/9
 ✔ Container lab6-web-1            Removed                                                                                                                                                                   0.7s
 ✔ Container lab6-frontend-build-1 Removed                                                                                                                                                                   0.1s
 ✔ Container lab6-php-app-1        Removed                                                                                                                                                                   6.1s
 ✔ Container lab6-certboot-1       Removed                                                                                                                                                                   0.1s
 ✔ Container lab6-python-app-1     Removed                                                                                                                                                                  10.3s
 ✔ Container lab6-mysql-1          Removed                                                                                                                                                                   1.2s
 ✔ Network lab6_front              Removed                                                                                                                                                                   0.6s
 ✔ Network lab6_default            Removed                                                                                                                                                                   0.4s
 ✔ Network lab6_back               Removed 

sudo docker compose up -d --wait
[+] up 9/9
 ✔ Network lab6_back               Created                                                                                                                                                                   0.0s
 ✔ Network lab6_front              Created                                                                                                                                                                   0.0s
 ✔ Network lab6_default            Created                                                                                                                                                                   0.1s
 ✔ Container lab6-mysql-1          Healthy                                                                                                                                                                   7.6s
 ✔ Container lab6-python-app-1     Healthy                                                                                                                                                                   7.6s
 ✔ Container lab6-certboot-1       Exited                                                                                                                                                                    7.6s
 ✔ Container lab6-frontend-build-1 Exited                                                                                                                                                                    7.6s
 ✔ Container lab6-php-app-1        Healthy                                                                                                                                                                   7.5s
 ✔ Container lab6-web-1            Healthy

sudo curl -k https://docker-compose.loc/api/users
[{"id":"1","username":"johndoe","email":"johndoe@example.com","image":"https:\/\/picsum.photos\/id\/64\/300\/300"},{"id":"2","username":"janedoe","email":"janedoe@example.com","image":"https:\/\/picsum.photos\/id\/65\/300\/300"},{"id":"3","username":"bobsmith","email":"bobsmith@example.com","image":"https:\/\/picsum.photos\/id\/342\/300\/300"},{"id":"4","username":"alicesmith","email":"alicesmith@example.com","image":"https:\/\/picsum.photos\/id\/375\/300\/300"},{"id":"5","username":"nesterenko","email":"nesterenko@example.com","image":"https:\/\/picsum.photos\/id\/1005\/300\/300"},{"id":"6","username":"lab6-test","email":"test@example.com","image":null}]

sudo docker compose down --volumes
[+] down 13/13
 ✔ Container lab6-web-1              Removed                                                                                                                                                                 0.5s
 ✔ Container lab6-certboot-1         Removed                                                                                                                                                                 0.1s
 ✔ Container lab6-python-app-1       Removed                                                                                                                                                                10.3s
 ✔ Container lab6-frontend-build-1   Removed                                                                                                                                                                 0.1s
 ✔ Container lab6-php-app-1          Removed                                                                                                                                                                 4.0s
 ✔ Container lab6-mysql-1            Removed                                                                                                                                                                 1.1s
 ✔ Volume lab6_db-data               Removed                                                                                                                                                                 0.0s
 ✔ Volume lab6_frontend-node-modules Removed                                                                                                                                                                 0.1s
 ✔ Volume lab6_certs                 Removed                                                                                                                                                                 0.1s
 ✔ Volume lab6_frontend-dist         Removed                                                                                                                                                                 0.1s
 ✔ Network lab6_front                Removed                                                                                                                                                                 0.3s
 ✔ Network lab6_default              Removed                                                                                                                                                                 0.8s
 ✔ Network lab6_back                 Removed

sudo docker compose up -d --wait
[+] up 13/13
 ✔ Volume lab6_frontend-node-modules Created                                                                                                                                                                 0.0s
 ✔ Volume lab6_frontend-dist         Created                                                                                                                                                                 0.0s
 ✔ Network lab6_front                Created                                                                                                                                                                 0.1s
 ✔ Volume lab6_certs                 Created                                                                                                                                                                 0.0s
 ✔ Network lab6_back                 Created                                                                                                                                                                 0.0s
 ✔ Volume lab6_db-data               Created                                                                                                                                                                 0.0s
 ✔ Network lab6_default              Created                                                                                                                                                                 0.0s
 ✔ Container lab6-certboot-1         Exited                                                                                                                                                                 12.6s
 ✔ Container lab6-frontend-build-1   Exited                                                                                                                                                                 12.6s
 ✔ Container lab6-mysql-1            Healthy                                                                                                                                                                12.6s
 ✔ Container lab6-python-app-1       Healthy                                                                                                                                                                12.6s
 ✔ Container lab6-php-app-1          Healthy                                                                                                                                                                12.5s
 ✔ Container lab6-web-1              Healthy

sudo curl -k https://docker-compose.loc/api/users
[{"id":"1","username":"johndoe","email":"johndoe@example.com","image":"https:\/\/picsum.photos\/id\/64\/300\/300"},{"id":"2","username":"janedoe","email":"janedoe@example.com","image":"https:\/\/picsum.photos\/id\/65\/300\/300"},{"id":"3","username":"bobsmith","email":"bobsmith@example.com","image":"https:\/\/picsum.photos\/id\/342\/300\/300"},{"id":"4","username":"alicesmith","email":"alicesmith@example.com","image":"https:\/\/picsum.photos\/id\/375\/300\/300"},{"id":"5","username":"nesterenko","email":"nesterenko@example.com","image":"https:\/\/picsum.photos\/id\/1005\/300\/300"}]

sudo docker compose down --volumes
[+] down 13/13
 ✔ Container lab6-web-1              Removed                                                                                                                                                                 0.5s
 ✔ Container lab6-php-app-1          Removed                                                                                                                                                                 5.2s
 ✔ Container lab6-certboot-1         Removed                                                                                                                                                                 0.1s
 ✔ Container lab6-frontend-build-1   Removed                                                                                                                                                                 0.1s
 ✔ Container lab6-python-app-1       Removed                                                                                                                                                                10.3s
 ✔ Container lab6-mysql-1            Removed                                                                                                                                                                 0.9s
 ✔ Volume lab6_frontend-dist         Removed                                                                                                                                                                 0.1s
 ✔ Volume lab6_db-data               Removed                                                                                                                                                                 0.0s
 ✔ Volume lab6_frontend-node-modules Removed                                                                                                                                                                 0.1s
 ✔ Volume lab6_certs                 Removed                                                                                                                                                                 0.1s
 ✔ Network lab6_front                Removed                                                                                                                                                                 0.5s
 ✔ Network lab6_back                 Removed                                                                                                                                                                 0.2s
 ✔ Network lab6_default              Removed

 sudo docker image rm lab6-python-app
Untagged: lab6-python-app:latest
Deleted: sha256:c216b3f558e9ca85cb04487c5b0b8b0263c08ab8633df2d985446a439e38b259

 sudo docker volume ls --filter label=com.docker.compose.project=lab6
DRIVER    VOLUME NAME

sudo rmdir frontend/node_modules frontend/dist

