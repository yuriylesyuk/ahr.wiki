## To install small, single-zone topology using profiles

?. Get ahr and set up ARHR_HOMR
```
git clone https://github.com/yuriylesyuk/ahr.git
```
?. Install a hybrid profile `small`
```
ahr/bin/hr-runtime-ctl install-profile $GOOGLE_CLOUD_PROJECT small
```



## To execute a test request

?. Run curl
```
curl --cacert $RUNTIME_SSL_CERT https://$RUNTIME_HOST_ALIAS/ping -v --resolve "$RUNTIME_HOST_ALIAS:443:$RUNTIME_IP" --http1.1
```