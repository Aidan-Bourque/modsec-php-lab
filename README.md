# Using modsec to create firewall rules 

In this lab we will be using modsec to create firewall rules to prevent php2shell attacks.

## Image setup

PHP image

```
docker build -t custom-php:latest ./images/php
```

modsec image

```
docker build -t custom-waf:latest ./images/modsec
```

## Deploy Containerlab

```
containerlab deploy -t lab.clab.yml
```

## Run firewall tests

### Test 1: Legitimate Traffic (404 OK)

```
docker exec -it clab-modsec-php-lab-attacker curl -i -X GET "http://10.0.1.3:8080/index.php?page=home"
```

 - Expected Output: HTTP/1.1 404

### Test 2: Non-Canonical Multipart Content-Type (403 Forbidden)

```
docker exec -it clab-modsec-php-lab-attacker curl -i -X POST "http://10.0.1.3:8080/" \
     -H "Content-Type: multipart/form-data,boundary=something" \
     -F "test=value"
```

 - Expected Output: HTTP/1.1 403 Forbidden

 ### Test 3: PHP Session Upload Progress Field (403 Forbidden)

 ```
 docker exec -it clab-modsec-php-lab-attacker curl -i -X POST "http://10.0.1.3:8080/" \
     -F "php_session_upload_progress=exploit_payload"
 ```

 - Expected Output: HTTP/1.1 403 Forbidden

 ## Clean up

 ```
containerlab destroy -t lab.clab.yml --cleanup
 ```