## Locally (useful for development)
Install minicubes from https://github.com/kubernetes/minikube/releases<br>
then https://kubernetes.io/docs/getting-started-guides/minikube/#instructions<br>


## AWS

Download kobs and kubectl following this [instructions](https://github.com/kubernetes/kops/blob/master/docs/aws.md).

To setup credentials for the aws command line
```
aws configure
```
Go to https://console.aws.amazon.com/iam/home?region=us-east-1#/users <br>
find your name<br>
Click in security credentials, and then Create access key.<br>

A kops user with the required permissions has already being created. (https://console.aws.amazon.com/iam/home?region=us-east-1#/users/kops?section=security_credentials)

An state store bucket has already being created (https://console.aws.amazon.com/s3/buckets/neuroglancer-state-store/?region=us-east-1&tab=overview)

```
export NAME=omniglancer.com          
export KOPS_STATE_STORE=s3://neuroglancer-state-store
```

## Credentials
```console
kubectl create secret generic key-secret \
--from-file=google-key=./client-secret.json \
--from-file=aws-key=./client-secret.json
```
where google-key file looks like:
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
