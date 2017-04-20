We have to secret files which has to be stored with that precise path.

/secrets/google-secret.json:
```json
{
  "type": "service_account",
  "project_id": "",
  "private_key_id": "",
  "private_key": "-----BEGIN PRIVATE KEY-----
something long here
---END PRIVATE KEY-----\n",
  "client_email": "",
  "client_id": "",
  "auth_uri": "",
  "token_uri": "",
  "auth_provider_x509_cert_url": "",
  "client_x509_cert_url": ""
}
```
/secrets/aws-secret.json:
```json
{
   "AWS_ACCESS_KEY_ID":"",
   "AWS_SECRET_ACCESS_KEY":""
}
```

### Mounting secrets inside your docker container
```
docker run -it -v /secrets:/secrets tartavull/neuroglancer bash
```
