```yaml
queue:
- name: test-pull-queue
  mode: pull
  acl:
    - user_email: {id}@developer.gserviceaccount.com 
    - writer_email: {id}@developer.gserviceaccount.com 

- name: pull-queue
  mode: pull
  acl:
    - user_email: {id}@developer.gserviceaccount.com 
    - writer_email: {id}@developer.gserviceaccount.com

- name: travis-pull-queue-1
  mode: pull
  acl:
    - user_email: {id}@developer.gserviceaccount.com 
    - writer_email: {id}@developer.gserviceaccount.com 

- name: travis-pull-queue-2
  mode: pull
  acl:
    - user_email: {id}@developer.gserviceaccount.com 
    - writer_email: {id}@developer.gserviceaccount.com 
```

Download this file as queue.yaml
and run
```
gcloud app deploy queue.yaml   
```