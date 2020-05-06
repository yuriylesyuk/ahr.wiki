# AHR User Guide


# 'Bootstrap' Environment Variables

* AHR_HOME - defined in $AHR_HOME/bin/ahr-env as a directory from which ahr-env is sourced unless set

* HYBRID_HOME - defined in $HYBRID_HOME/<runtime-config-file> as a directory from which ahr-env is sourced unless set

* PROJECT - defined in and sourced from $HYBRID_HOME/<runtime-config-file>

* KUBECONFIG -config file that kubectl uses to hold cluster credentials configuration

# Autocomplete

Staying in the flow is important. One of the usability aspects, autocomplete functionality facilitate it. 

ahr implements bash autocompletion. Two files, `ahr-completion.bash` and `apigeectl-completion.bash` are provided in the `$AHR_HOME/bin` directory. They are sourced via `$AHR_HOME/bin/ahr-env`. 

In addition, `$AHR_HOME/bin/ahr-env` scripts configures `kubectl` completion and aliases it to `k`.

# Functions

`bin/ahr-lib.sh` contains source-able collection of useful bash functions.  Every ahr-*-ctl scripts sources it at the beginning of its execution. However, you can source it into your shell environment.
```
source $AHR_HOME/bin/ahr-lib.sh
```

## token()

`token()` function solves the problem of active access token for your logged in identity that you can use for curl requests as Apigee Org Administrator. It piggybacks on `gcloud config config-helper` command that checks if the access token hasn't expired and if it did, refreshes it automatically. It is especially useful in CI/CD use case scenarios. 

You can use the token by supplying it in the following fashion: 
```
curl -X POST -H "Authorization: Bearer $(token)" -H "Content-Type:application/json" "https://apigee.googleapis.com/v1/organizations/$ORG"
```

## vaml()
`vaml()` invokes vim with color-coding for yaml inputs. 
```
k get pods apigee-cassandra-0 -o yaml | vaml
```

## get_password()
'get_password()' function accepts a password in a secure way during interactive session, ie, without reflecting it at the command line. As we do not flash the password, there is a danger of mis-typing it. Therefore, it is important to ask it twice and compare inputs, then repeat unless equals.

```
export PASSWORD=$(get_password)
```

# Idioms
## Idioms: Ad-hoc cluster delete with subshell
```
(CLUSTER=emea-cs-hybrid-demo6-cluster; CLUSTER_ZONE=europe-west1-b; ahr-cluster-ctl delete)
```
