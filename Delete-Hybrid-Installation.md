### Delete Hybrid Installation

?. Delete cluster
```
ahr-cluster-ctl delete
```

?. Delete Service Accounts
```
# reset setsync identity
ahr-runtime-ctl setsync ""

# delete hybrid service accounts
ahr-sa-ctl delete all
```

