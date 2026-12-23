# docker\-compose commands

## Useful repeat commands


```
docker load -i photones-amd64.tar.gz
```

```
docker load -i photones-rest-api-amd64.tar.gz
```

```
docker compose -f docker-compose.yml --env-file .env.build up  
```

`# -d to suppress logs`

---

```
docker compose -f docker-compose.yml ps
```

```
docker compose -f docker-compose.yml down
```

---

RICK TEST CONFIG FILES:

```
docker compose -f docker-compose.RICK.yml --env-file .env.build up 
```

```
docker compose -f docker-compose.TEST.yml --env-file .env.build up 
```


---



```
docker logs -f docker-compose-broker-1
docker logs -f docker-compose-handler-1
docker logs -f docker-compose-server-1
docker logs -f docker-compose-searcher-1
```


```
docker exec -it docker-compose-handler-1 bash
docker exec -it docker-compose-broker-1 bash
docker exec -it docker-compose-searcher-1 bash
docker exec -it docker-compose-server-1 bash
```


---

WINDOWS

```
docker compose -f docker-compose.windows.yml up -d
docker compose -f docker-compose.windows.yml ps
```
