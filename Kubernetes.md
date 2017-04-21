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
kubectl create secret generic secrets \
--from-file=google-secret.json=/secrets/google-secret.json \
--from-file=aws-secret.json=/secrets/aws-secret.json
```

## Larger cluster
If you have more than 50 pods, you might need to increase the number of domain name servers:
`kubectl --namespace=kube-system scale deployment kube-dns --replicas=<NUM_YOU_WANT>`
