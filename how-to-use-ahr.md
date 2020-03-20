# AHR User Manual


# 'Bootstrap' Environment Variables

* AHR_HOME - defined in $AHR_HOME/bin/ahr-env as a directory from which ahr-env is sourced unless set

* HYBRID_HOME - defined in $HYBRID_HOME/<runtime-config-file> as a directory from which ahr-env is sourced unless set

* PROJECT - defined in and sourced from $HYBRID_HOME/<runtime-config-file>

* KUBECONFIG -config file that kubectl uses to hold cluster credentials configuration


# Ad-hoc cluster delete with subshell
```
(CLUSTER=emea-cs-hybrid-demo6-cluster; CLUSTER_ZONE=europe-west1-b; ahr-cluster-ctl delete)
```
