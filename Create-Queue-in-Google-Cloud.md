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
```