# Docker Build Command\[s\]

# New ClrSk Build

```
docker build --platform linux/amd64 -t {your-image-name} .

docker build --platform linux/amd64 -t ClrSk-web-ui . 
docker build --platform linux/amd64 -t ClrSk-client-api . 
docker build --platform linux/amd64 -t ClrSk-rest-api . 
docker build --platform linux/amd64 -t ClrSk-auth-service . 
docker build --platform linux/amd64 -t ClrSk-api . 
docker build --platform linux/amd64 -t frame-extractor-api . 
docker build --platform linux/amd64 -t segmentation-api . 
```


#### On Apple Silicon

```
docker build --platform linux/amd64 -t your-image-name .

## ARM Comnpile               {platform: linux/arm64/v8} 
```


Brave Search Result: <https://search.brave.com/search?q=docker+build+plain+no+cache&summary=1&conversation=bdc42f6ec24122554e7f33>  

---

# Making a new Legacy Search Engine ‘ClrSk’   
docker image 

#### PhotonES build

```
docker build --no-cache --progress=plain --platform linux/amd64 -t photones-amd64 .
docker build --no-cache --progress=plain --platform linux/amd64 -t ClrSk-rest-api .
docker build --no-cache --progress=plain --platform linux/amd64 -t ClrSk-api .
```


---

# Export a docker build to an image to be loaded externally

\[Examples\]  <https://docs.docker.com/reference/cli/docker/image/save/> 

#### PhotonES

```
docker save --output photones-amd64.tar.gz photones-amd64 
```

#### ClrSk REST API

```
docker save --output photones-rest-api-amd64.tar.gz ClrSk-rest-api-amd64 
```


---

#### ** Other Examples:**

```
docker save busybox > busybox.tar

 ls -sh busybox.tar

2.7M busybox.tar

 docker save --output busybox.tar busybox

 ls -sh busybox.tar

2.7M busybox.tar

 docker save -o fedora-all.tar fedora

 docker save -o fedora-latest.tar fedora:latest
```
