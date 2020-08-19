This Walkthrough is BYOP-oriented [Bring-Your-Own-Project. It was tested in a Qwiklabs environment.

?. If not, be in the home directory
```
cd ~
```

?. Clone ahr git repository. Confir
```
git clone https://github.com/yuriylesyuk/ahr.git
```
?. Define AHR_HOME variable and add bin directory to the PATH
```
export AHR_HOME=~/ahr
export PATH=$AHR_HOME/bin:$PATH
```

## Hybrid Install Environment
?. Configure hybrid install environment location
```
export HYBRID_HOME=~/apigee-hybrid-install
export HYBRID_ENV=$HYBRID_HOME/hybrid-130.env
```
?. Create HYBRID_HOME directory, if it does not exist.
```
mkdir -p $HYBRID_HOME
```
?. Use provided example configuraton for a small footprint hybrid runtime cluster.
```
cp $AHR_HOME/examples/hybrid-demo6-sz-s-1.3.0.sh $HYBRID_ENV
```

TODO: Add tour on HYBRID_ENV variables; or vi `$HYBRID_ENV`


## Define working GCP Project
?. Set up variable $PROJECT as appropriate. 

> NOTE: If your gcloud config points at a correct project name, you can use
> ```
> export PROJECT=$(gcloud config get-value project)
> ```

?. If we are in the Qwiklabs projects, use following command
```
export PROJECT=$(gcloud projects list --filter='project_id~qwiklabs-gcp' --format=value'(project_id)')
```
?. To verify environment variable,
```
echo $PROJECT

?. To configure gcloud config set
```
gcloud config set project $PROJECT
```
?. Configure REGION variable in current a current session. We are using contents of $HYBRID_END as a single source of truth.
```

?. Enable required APIs

# enable apis
```
ahr-verify-ctl api-enable
```
?. Verify and observe list of APIs that are required to be enabled for Apigee Hybrid
```
ahr-verify-ctl api-check
```

?. Create regional load balancer we will use for istio ingress gateway configuration.
```
gcloud compute addresses create runtime-ip --region $REGION
```

## Source Environment Variables that comprise Hybrid configuration
```
source $HYBRID_ENV
```
# Create GKE Cluster
?. 


