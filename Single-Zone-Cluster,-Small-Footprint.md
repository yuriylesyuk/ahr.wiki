# Walkthrough: Single-Zone Cluster, Small Runtime

## Plan and configure your cluster 
vi hybrid-demo6-sz-s-1.1.sh

```
export PROJECT=emea-cs-hybrid-demo6
export REGION=europe-west1

export CLUSTER_CONFIG_FILE=cluster-sz.json

export CLUSTER_VERSION=1.13

export CLUSTER_ZONE=europe-west1-b
export CLUSTER_LOCATIONS='"europe-west1-b"'
```


## Plan your [static] ip addresses in the region or...
```
export RUNTIME_IP=35.241.135.204

export MART_IP=34.76.212.108
```


## Configure and initialize environment variables and settings
```
cd ~/apigee-hybrid/hybrid-demo6-1.1

source ~/apigee-hybrid/hybrid-demo6-1.1/hybrid-demo6-sz-s-1.1.sh
source ~/apigee-hybrid/ahr/bin/ahr-env
source <(ahr-runtime-ctl home)
```

## Generate Cluster json and create cluster
```
ahr-cluster-ctl template $AHR_HOME/templates/cluster-single-zone-one-nodepool-template.json > $CLUSTER_CONFIG_FILE

ahr-cluster-ctl create
```

## Generate Runtime Configuration yaml file and Install Runtim
```
ahr-runtime-ctl template $AHR_HOME/templates/overrides-small-template.yaml > $HYBRID_CONFIG_FILE

ahr-runtime-ctl install
```

