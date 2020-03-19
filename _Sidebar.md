## [ [[images/ahr-logo.png|width=30px|alt=AHR Logo]] AHR-*-CTL ](Home)

# TODO:
[ ] WIP:yl: CLUSTER_CONFIG_FILE-->CLUSTER_CONFIG

[ ] WIP:yl: HYBRID_CONFIG_FILE-->RUNTIME_CONFIG

[ ] ahr-runtime-ctl home --> ahr-runtime-ctl env

[ ] dc-all as common to dc#

[ ] CASSANDRA_STORAGE_CAPACITY=15Gi :: Verify if node storage cap fits 

[ ] delete cassandra storage as part of delete operation

[ ] DOCO: the goal is not to substitute kubectl, apigeectl, or gcloud. the goal is to augment their functionality.

[ ] Mac instructions

   [ ] add envsubst via brew getext(?)

### Scenarios
  * [Single-Zone cluster, Small footprint](Single-Zone-Cluster,-Small-Footprint)
  * [Multi-Zone cluster, Large footprint](Multi-Zone-cluster,-Large-footprint)
  * [Dual DC cluster, Large footprint](Dual-DC-cluster,-Large-footprint)
    * [Create Clusters](Dual-DC-cluster,-Large-footprint#create-clusters)
    * [Cassandra](Dual-DC-cluster,-Large-footprint#cassandra-ring) 
    * [Runtimes](Dual-DC-cluster,-Large-footprint#create-runtimes) 
    * [API Ingress Troubleshooting](API-Ingress-Troubleshooting)
  * [Delete Hybrid Installation](Delete-Hybrid-Installation)

### Troubleshooting Flows
  * [Synchronizer: re-create with different id](Synchronizer-re-create-with-different-id)
  * [Pod-to-pod Connectivity](pod-to-pod-connectivity)
