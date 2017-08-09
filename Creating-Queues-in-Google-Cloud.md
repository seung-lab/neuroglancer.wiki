```yaml
queue:
- name: test-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com

- name: travis-pull-queue-1
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: travis-pull-queue-2
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: wms-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 
    
- name: wms-test-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: it-test-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: jz-test-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: jingpeng-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

- name: jingpeng-test-pull-queue
  mode: pull
  acl:
    - user_email: 830953782987@developer.gserviceaccount.com 
    - writer_email: 830953782987@developer.gserviceaccount.com 

```

Download this file as queue.yaml and run the following. Note that the name of the file and the top attribute `queue:` must match. Don't remove any item of the queuenames, otherwise the queue will be deleted and affect other people's usage! You can get {id} from /secrets/google-secrets.json
```
gcloud app deploy queue.yaml   
```