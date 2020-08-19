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



