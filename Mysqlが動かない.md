docker-compose.yml
```
### MySQL ################################################
    otonari_mysql:
      container_name: ${APP_NAME}_mysql
      image: ${IMAGE_ID}/${APP_NAME}_mysql
      platform: linux/x86_64
      build:
        context: docker/mysql
        args:
          - MYSQL_VERSION=${MYSQL_VERSION}
      environment:
        - MYSQL_DATABASE=${MYSQL_DATABASE}
        - MYSQL_USER=${MYSQL_USER}
        - MYSQL_PASSWORD=${MYSQL_PASSWORD}
        - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
        - TZ=${WORKSPACE_TIMEZONE}
      volumes:
        - ${DATA_PATH_HOST}/mysql:/var/lib/mysql
        - ${MYSQL_ENTRYPOINT_INITDB}:/docker-entrypoint-initdb.d
      ports:
        - "${MYSQL_PORT}:3306"
      networks:
        - backend
```

## platform: linux/x86_64

M1Mac環境でDockerのMySQLを動かす
https://qiita.com/toyoyuto618/items/f225e1b2ab22ca5adf33

⇩こういうエラーが出る。
```
failed to solve: mysql:5.7.35: no match for platform in manifest sha256:b8814059bbd9c80b78fe4b2b0b70cd70fe3772b3c5d8ee1edfa46791db3224f9: not found
```

上記記事のこれを採用する。
```
version: "3"
services:
  db:
    image: mysql:8.0
    platform: linux/x86_64
(省略)

```
