# MOZEE Support



## 2026-01-13 (Monday)


Running with updated images and now Rob is reporting:

Sending this

```
{
    "db_name": "/databases/PublicDemo_Data.pip",    
    "resolution": 4,
    "root_dir:": "/media/PublicDemo_Data"
}
```


**Rob Smith**  [2:49 PM](https://dejavuaiinc.slack.com/archives/C0A48UAEFEX/p1768254561375219)  

Well I don't get a 500 anymore! But here is what I get.

```
{
    "detail": [
        {
            "type": "missing",
            "loc": [
                "body",
                "root_dir"
            ],
            "msg": "Field required",
            "input": {
                "db_name": "/databases/PublicDemo_Data.pip",
                "resolution": 4,
                "root_dir:": "/media/PublicDemo_Data"
            }
        }
    ]
}
```





**Rick Fisher**  [2:58 PM](https://dejavuaiinc.slack.com/archives/C0A48UAEFEX/p1768255122827259) can you give me a screen shot of your ./volumes/media folder?

**Rob Smith**  [3:00 PM](https://dejavuaiinc.slack.com/archives/C0A48UAEFEX/p1768255203403309) image.png 

---

## 2026-01-06 (Tuesday)

Rob Smith reported  : 

> After doing a fresh install I am getting the 
> 
> ```
> psycopg2 
> ```
> 
> error again.

Missing Module error


---

Solution:

PROJECT: ** photones-rest-api:**

Update file requirements.txt  to import  “psycopg2-binary”, not “psycopg2”.

- The one is source, the -binary is complied deployables. 

---

Issue #2 \[**01/07/2026 Wednesday**  *2:18am* \]

> ```
>   File "<frozen importlib._bootstrap>", line 1050, in _gcd_import
>   File "<frozen importlib._bootstrap>", line 1027, in _find_and_load
>   File "<frozen importlib._bootstrap>", line 992, in _find_and_load_unlocked
>   File "<frozen importlib._bootstrap>", line 241, in _call_with_frames_removed
>   File "<frozen importlib._bootstrap>", line 1050, in _gcd_import
>   File "<frozen importlib._bootstrap>", line 1027, in _find_and_load
>   File "<frozen importlib._bootstrap>", line 1004, in _find_and_load_unlocked
> ModuleNotFoundError: No module named 'admin_rest_api'
> ```

Why doesn’t the REST-API think it doesn’t have this module?  ***admin-rest-api***?

- investigating


Uvicorn for Search fucntions starts just fine.

The ADMIN does not start (port 9191)

`netstat -tuln | grep 9191` 


---


I am building a new image and sending it to MOZEE with the hopes these weird problems are just my local issue.
