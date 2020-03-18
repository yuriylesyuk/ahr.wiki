# API ring-out

Checking a ping proxy along its execution path.


### dc1-cluster
Identify Cluster IP for apigee-runtime pod in dc1-cluster.
```
kubectl get svc
```
Output
```
apigee-runtime-emea-cs-hybrid-demo2-test        ClusterIP   *10.48.0.253* 
```
k describe svc   apigee-runtime-emea-cs-hybrid-demo2-test
Endpoints:         10.44.0.11:8443,10.44.1.13:8443

### Getting an Alpine shell
# https://gist.github.com/so0k/860b570276a86adc38b75cb859bf4c16

kubectl run --generator=run-pod/v1 --image=alpine:3.5 -it alpine-shell -- /bin/sh

# https://hub.docker.com/r/radial/busyboxplus
kubectl run curl --generator=run-pod/v1 -it --image=radial/busyboxplus:curl

# dc1-cluster cluster ip
curl https://10.48.0.253:8443/ping -v -k

# dc2-cluster cluster ip
curl https://10.48.16.241:8443/ping -v -k


