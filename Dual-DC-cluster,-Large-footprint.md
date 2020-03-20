
# Plan topology and layout

The main tasks to create a dual data centre are: 

- Plan your cluster, hybrid topology layout, and required infrastructure components;
- Create clusters;
- Create multi-DC Cassandra ring;
- Install Runtimes in each data centre;
- Configure GTM.


## Topology and Configuration

?. Let's define configuration of the installation.

Project: `emea-cs-hybrid-demo6`

Cluster Type: `Multi-Zonal`


| | config | region/zones | data x 3 | runtime x 3 |
|-|-|-|-|-|
| common | dc-all.sh |  | n1-standard-4  | n1-standard-4 |
| dc1-cluster | dc1-cluster-s-1.1.0.sh | us-east1 b, c, d |   |  |
| dc2-cluster | dc2-cluster-s-1.1.0.sh | asia-east1 a, b, c |  |  |

> **NOTE:** Keep an eye on total core count as well as mem requirements. COMING SOON: resource calculator...

## Environment Configuration Bootstrap

TODO: [ ] those are generic ahr usage instructions. move to a separate page.



?. Clone ahr and source ahr environment


> **NOTE:** ahr scripts require yq for yaml file processing.
> To install yq on linux:
> 
> `curl -L https://github.com/mikefarah/yq/releases/download/3.2.1/yq_linux_amd64 -o ~/bin/yq`
> 
> `chmod +x ~/bin/yq`

```
mkdir -p ~/apigee-hybrid
cd ~/apigee-hybrid
git clone https://github.com/yuriylesyuk/ahr

export AHR_HOME=~/apigee-hybrid/ahr
```

?. Create a project directory: 
```
export HYBRID_HOME=~/apigee-hybrid/dual-dc-hybrid-110
mkdir -p $HYBRID_HOME
```


?. Copy examples of dual dc environment variable files.

```
cp $AHR_HOME/examples/dc-all.sh $HYBRID_HOME
cp $AHR_HOME/examples/dc1-cluster-l-1.1.0.sh $HYBRID_HOME
cp $AHR_HOME/examples/dc2-cluster-l-1.1.0.sh $HYBRID_HOME
```

?. Runtime Configuration

```
vi $HYBRID_HOME/dc-all.sh
```

Consider varibles common to every data centre. Put them inot dc-all.sh config file. Define differing elements in the each data centre file.

Three main groups of variables are:

* Hybrid version
* Project definition
* Cluster parameters
* Runtime configuration

TODO:? [ ] Expand??
> Changes in this case:
> ```
> export PROJECT=emea-cs-hybrid-demo6
> 
> # as we plan to use apigeeconnect, in this version mart ip and hostname must be defined but will not be used.
> export MART_HOST_ALIAS=$ORG-mart.hybrid-apigee.net
> export MART_IP=35.197.194.6
> 
> TODO: configure lb first!
> 
> for each DC
>    regions and zones 
>    runtime IPs 
> ```



### Define working environement configuration

?. We keep things nice and tidy, and define cluster credentials config file in the project directory.
```
export KUBECONFIG=$PWD/config-dual-dc
```

?. Configure kubectl aliases and autocomplete, ahr-*-ctl path, and current project setting.
```
source $HYBRID_HOME/dc-all.sh
source $AHR_HOME/bin/ahr-env
```
Check that project reflect correct project.

?. OPTIONAL: You can cd to a project directory, however to keep things CI/CD-friendly, all file invocations are using full paths, and therefore current-location independent.

```
cd $HYBRID_HOME
```

## create dc1 cluster config json and the cluster

```
(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh;

ahr-cluster-ctl template $CLUSTER_TEMPLATE > $CLUSTER_CONFIG;

ahr-cluster-ctl create
)
```

# create dc2 cluster config json and the cluster
(
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh;

ahr-cluster-ctl template $CLUSTER_TEMPLATE > $CLUSTER_CONFIG;

ahr-cluster-ctl create
)

After the clusters are created, your config-dual-dc has two DCs configured, dc1-cluster and dc2-cluster.




?. Source kubectl configuration for a dc1 and check a cluster version
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh;
source <(ahr-runtime-ctl home)
kubectl version

> **TIP:** Your session will expire. This is a set of statements to copy-and-paste it to your terminal to reset it again to point to a Project level [+ DC1 cluster [+ project directorty]]:
> ``` 
> # for project level
> export AHR_HOME=~/apigee-hybrid/ahr
> export HYBRID_HOME=~/apigee-hybrid/dual-dc-hybrid-110
> export KUBECONFIG=$HYBRID_HOME/config-dual-dc
>
> source $HYBRID_HOME/dc-all.sh
> source $AHR_HOME/bin/ahr-env
> ```
> ```
> # for DC-cluster level
> source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh
> source <(ahr-runtime-ctl home)
> ```
> ```
> # go to project directory
> cd $HYBRID_HOME
> ```

# Create Service Accounts

In our case, we create a set of project SAs that are used for each cluster.
```
ahr-sa-ctl create all
```


### Validate runtime configuration

```
(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh
source <(ahr-runtime-ctl home)

ahr-verify
)

(
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh
source <(ahr-runtime-ctl home)

ahr-verify
)

```

> **TIP:** ahr-verify stops on error. User
> ```
> ahr-verify --stoponerror=false
> ```
> if you want to check all known violations.

## Create dc1 and dc2 cluster runtime config yaml
```
(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh;
source <(ahr-runtime-ctl home)

ahr-runtime-ctl template $RUNTIME_TEMPLATE > $RUNTIME_CONFIG;
)

(
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh;
source <(ahr-runtime-ctl home)

ahr-runtime-ctl template $RUNTIME_TEMPLATE > $RUNTIME_CONFIG;
)
```

## Get hybrid code
```
ahr-runtime-ctl get
```

## Installing Supporting Components

```
# dc1
(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh;
source <(ahr-runtime-ctl home)

# unfortunately, apigeectl is location-sensitive. We must run the command while 
# in the $APIGEECTL_HOME
cd $APIGEECTL_HOME
apigeectl init -f $RUNTIME_CONFIG
)

# dc2
(
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh;
source <(ahr-runtime-ctl home)

# unfortunately, apigeectl is location-sensitive. We must run the command while 
# in the $APIGEECTL_HOME
cd $APIGEECTL_HOME
apigeectl init -f $RUNTIME_CONFIG
)
```

[[images/dc1-init-workloads.png]]

# Cassandra Ring


To setup Cassandra Ring, we follow those steps:

* Install Cassandra in DC1
* Boot up a new region DC2 with an external seed from DC1
* Change seed host in DC2 back to its local cluster
* Reconfigure replication and rebuild nodes


?. Install Cassandra in dc1

```
(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh
source <(ahr-runtime-ctl home)

cd $APIGEECTL_HOME
apigeectl -c cassandra apply -f $RUNTIME_CONFIG
)
```


> **TIP:** If you need to delete Cassandra component, don't forget about PVCs.
> ```
> (cd $APIGEECTL_HOME
> apigeectl -c cassandra delete -f $RUNTIME_CONFIG
> kubectl delete pvc -l app=apigee-cassandra
> )

?. Check Cassandra ring status
```
kubectl --context dc1-cluster -n apigee exec -it apigee-cassandra-0 -- nodetool status
```
Output:
```
Datacenter: dc-1
================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Tokens       Owns (effective)  Host ID                               Rack
UN  10.44.0.5  90.72 KiB  256          100.0%            bcbee035-2984-4e09-bec3-d117fbbbf80d  ra-1
UN  10.44.3.3  94.15 KiB  256          100.0%            744e362b-d911-470d-8cd0-ff5dec0da4d8  ra-1
UN  10.44.5.3  112.3 KiB  256          100.0%            43c8ed0a-bf87-44da-ac6d-fc5ece8298f5  ra-1
```


## dc2


# seed
kubectl get pods -o wide
apigee-cassandra-0                      1/1     Running     0          25m   10.44.5.9   gke-dc1-cluster-apigee-data-6d0068bf-j3bb 


kubectl -n apigee exec -it apigee-cassandra-0 -- nodetool status
Datacenter: dc-1
================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Tokens       Owns (effective)  Host ID                               Rack
UN  10.44.5.9  112.29 KiB  256          100.0%            c99f31f3-bb91-4824-9e04-bb959a45264c  ra-1
UN  10.44.2.6  94.16 KiB  256          100.0%            e05488b8-267a-48d7-ac9f-681db8dd2189  ra-1
UN  10.44.3.6  95.8 KiB   256          100.0%            b331a769-6859-4c1c-a3b2-2e69cd0d0d3c  ra-1


cassandra:
  multiRegionSeedHost: 10.44.5.9
  datacenter: "dc-2"
  rack: "ra-1"

# Seed hosts are local cluster members. To boot up a new region an external seed host is required. Once a region boots up you need to change the seed hosts back to their local clusters in overrides.yaml and then reapply the configuration.

## dc2 cluster Root CA certificate and key
# 1. create namespace cert-manager in dc2
# 2. fetch certificates from dc1, apigee-ca
# 3. put certificates to dc2
kubectl --context=dc2-cluster create namespace cert-manager

kubectl --context=dc1-cluster get secret apigee-ca --namespace=cert-manager --export -o yaml | kubectl --context=dc2-cluster apply --namespace=cert-manager -f -



## dc2 runtime config file
## create dc1 cluster config json and the cluster
(
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh
source <(ahr-runtime-ctl home)

ahr-runtime-ctl template $RUNTIME_TEMPLATE > $RUNTIME_CONFIG;

#ahr-runtime-ctl install
)

yq m -i dc2-runtime.yaml - <<EOF                                                          
cassandra:
  multiRegionSeedHost: 10.44.5.9
  datacenter: "dc-2"
  rack: "ra-1"
EOF

# init
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh;
cd $APIGEECTL_HOME
apigeectl init -f $RUNTIME_CONFIG


## Cassandra: apply
(cd $APIGEECTL_HOME
apigeectl -c cassandra apply -f $RUNTIME_CONFIG)

## Debug: Name does not resolve
ERROR io.apigee.common.format.ErrorMessages - getFormattedMessage() : Unable to locate a resource bundle for error code apigee-cassandra-0.apigee-cassandra.apigee.svc.cluster.local,10.44.5.9: Name does not resolve
dc2:
apigee-cassandra-0: node: gke-dc2-cluster-apigee-data-999924fc-219f
ID=89c853733329be87ca69552b50a281bf3ca498b911b455dc49a4c1de6ad50a74


## yq d -i dc2-runtime.yaml cassandra.multiRegionSeedHost
# /apigee-hybrid/dual-dc-hybrid/apigeectl_1.1.0-3c87bc2_linux_64/templates/4_cps-cassandra-setup.yaml
{{- if .cassandra.multiRegionSeedHost }}
{{- $cassSeed = (printf "%s" .cassandra.multiRegionSeedHost) }}
{{- end }}

# Troubleshooting 'stale'/remnant cassandra nodes
##!! kubectl get pods
##!! nodetool status
##!! nodetool removenode 
NOTE: nodetool decommission to a live node, or nodetool removenode (to any other machine) to remove a dead one.

## Cassandra Ring
kubectl run -i --tty --restart=Never --rm --image google/apigee-hybrid-cassandra-client:1.0.0 cqlsh


cqlsh apigee-cassandra-0.apigee-cassandra.apigee.svc.cluster.local -u 

.
ddl_user --ssl

iloveapis123


SELECT * from system_schema.keyspaces;


ALTER KEYSPACE cache_emea_cs_hybrid_demo2_hybrid WITH replication = {'class': 'NetworkTopologyStrategy', 'dc-1':3, 'dc-2':3};
ALTER KEYSPACE kms_emea_cs_hybrid_demo2_hybrid WITH replication = {'class': 'NetworkTopologyStrategy', 'dc-1':3, 'dc-2':3};
ALTER KEYSPACE kvm_emea_cs_hybrid_demo2_hybrid WITH replication = {'class': 'NetworkTopologyStrategy', 'dc-1':3, 'dc-2':3};
ALTER KEYSPACE perses WITH replication = {'class': 'NetworkTopologyStrategy', 'dc-1':3, 'dc-2':3};
ALTER KEYSPACE quota_emea_cs_hybrid_demo2_hybrid  WITH replication = {'class': 'NetworkTopologyStrategy', 'dc-1':3, 'dc-2':3};



kubectl --context=dc2-cluster exec apigee-cassandra-0 -n apigee  -- nodetool rebuild dc-1
kubectl --context=dc2-cluster exec apigee-cassandra-1 -n apigee  -- nodetool rebuild dc-1
kubectl --context=dc2-cluster exec apigee-cassandra-2 -n apigee  -- nodetool rebuild dc-1

## Update the seed hosts. Remove multiRegionSeedHost:

[ ] HACK remove seed section in 4_cps-cassandra-setup.yaml (see above)
[ ] remove '  multiRegionSeedHost: 10.44.5.9' in dc2-runtime.yaml
[ ] delete pod/apigee-cps-setup-emea-cs-hybrid-demo2
[ ] re-apply; check: apigee-cps-setup-emea-cs-hybrid-demo2 in dc2-cluster
(cd $APIGEECTL_HOME
apigeectl -c cassandra apply -f $RUNTIME_CONFIG)




---
---


## Create Runtimes

### create service accounts

(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh;
source <(ahr-runtime-ctl home)
ahr-runtime-ctl template $RUNTIME_TEMPLATE > $RUNTIME_CONFIG;

ahr-verify

ahr-runtime-ctl install
)


## apply runtime in dc-2
(
source $HYBRID_HOME/dc2-cluster-l-1.1.0.sh
source <(ahr-runtime-ctl home)
ahr-runtime-ctl template $RUNTIME_TEMPLATE > $RUNTIME_CONFIG;

ahr-verify

ahr-runtime-ctl install
)


# Delete Dual DC Cluster
(
source $HYBRID_HOME/dc1-cluster-l-1.1.0.sh
ahr-cluster-ctl delete
)
TODO: add others



