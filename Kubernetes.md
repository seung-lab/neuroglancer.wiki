## Locally (useful for development)
Install minicubes from https://github.com/kubernetes/minikube/releases<br>
then https://kubernetes.io/docs/getting-started-guides/minikube/#instructions<br>


## Using kops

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

# using Juju
First create a juju controller<br>
```bash
$ juju bootstrap aws/us-east-1                        
Creating Juju controller "aws-us-east-1" on aws/us-east-1
Looking for packaged Juju agent version 2.0.2 for amd64
Launching controller instance(s) on aws/us-east-1...
 - i-041bc99b681b95549 (arch=amd64 mem=4G cores=2)
Fetching Juju GUI 2.5.2
Waiting for address
Attempting to connect to 172.31.22.225:22
Attempting to connect to 34.203.239.51:22
Logging to /var/log/cloud-init-output.log on the bootstrap machine
Running apt-get update
Running apt-get upgrade
Installing curl, cpu-checker, bridge-utils, cloud-utils, tmux
Fetching Juju agent version 2.0.2 for amd64
Installing Juju machine agent
Starting Juju machine agent (service jujud-machine-0)
Bootstrap agent now started
Contacting Juju controller at 172.31.22.225 to verify accessibility...
Bootstrap complete, "aws-us-east-1" controller now available.
Controller machines are in the "controller" model.
Initial model "default" added.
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
