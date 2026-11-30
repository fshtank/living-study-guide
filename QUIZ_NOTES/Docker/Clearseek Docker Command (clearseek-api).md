# ClrSk Docker Command \(ClrSk\-api\)

From Bogdan:

cd ClrSk/                                                                                      

  # core (C++ runtime stage)                                                                                                                                           

```
  docker build -f docker/Dockerfile --target ClrSk-core -t ClrSk-core:latest .
```

  # api (FastAPI stage, reuses core's layers via cache)                                                                                                                
 

```
 docker build -f docker/Dockerfile --target ClrSk-api  -t ClrSk-api:latest .
```

                                                                                

  Run the core one first — the api stage shares intermediate layers (python-base, cpp-builder) and will hit the cache. Then 

```
docker compose up -d
```

 in                    
  ClrSk\_helm\_docker\_compose/docker-compose/ to recreate the stack on the new images (without --build, which would trigger the compose-side build block and  
  overwrite the tags).                                                                                                                                               

1 Like reaction.
