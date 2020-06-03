# Hybrid Ingress Self-Signed Certificates Walkthrough
We are going to visit all stops on creating and configuring self-signed certificates for Istio Ingress configuration.

As usual, we also will refresh and collect here useful troubleshooting commands. 


## How to create Single Self-signed Certificate that curl recognises

In a generic case, there is a CA root key that is used generate a ca authority certificate. The ca key is used to sign an intermediate certificate request to produce an intermediate certificate and there is an intermediate key that was used to generate an intermediate certificate authority request, that is used to sign a leaf certificate request that was signed by a leaf key, that is used to sign a certificate request to generate a leaf certificate. The ca, intermediate, and leaf certificates comprise a trust chain that is used to validate the certificate. Self-signed certificates do not change the mechanics of PKI framework. They merely make CA root certificate configuration step explicit. 

If the sentence above sounds like a mouthful and feels complex, that because, without some investment and practice, it is. Keep reading on PKI until you can easily explain it to a colleague during an office party.

In practice, in many cases it makes sense to cut some corners and generate a single self-signed certificate that would be used as both, ca root certificate, and the trust chain.

If not configured correctly, your certificate will be rejected. Stackoverflow is full of [advice to use -k](https://serverfault.com/questions/121768/curl-or-ssl-problems-how-to-solve) to 'solve' this problem. Don't! The ignorance is never a good solution, especially in matters of security.

The problem is that nowadays there are some security-related predicates and conditions that need to be satisfied before you can add --cafile option and drop -k option.

## What makes certificate CA Authority-grade

Originally, a simple openssl command was needed to create a certificate you were able to trust and use. As the time goes by, vulnerabilities, computational progress, and security best practices gradually introduce new requirements for a well-defined certificate. It happens in the form of checks that OSs, Browsers, and/or underlying libraries that PKI-related tools are using. If a check failed, the certificate is not accepted as valid.

Only some examples: 
- SANs are mandatory;
- basicConstrains and keyUsage declarations as appropriate are required;
- Minimal strength ciphers and key lengths are cryptographic properties need to be considered;
- Digital signature algorithms selection (RSA vs ECDSA).


## Set up environment variables for your project/organization/environment
```
export PROJECT=apigee-sme-academy-emea-anthos
export REGION=europe-west1

export HYBRID_HOME=~/qwiklabs-hybrid-player-envs/$PROJECT

export ORG=$PROJECT
export ENV=test

export RUNTIME_HOST_ALIAS=api.exco.com
export RUNTIME_SSL_CERT=$HYBRID_HOME/exco-hybrid-crt.pem
export RUNTIME_SSL_KEY=$HYBRID_HOME/exco-hybrid-key.pem

gcloud config set project $PROJECT
```

## Typical error for a certificate that cannot be trusted
```
...
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.haxx.se/docs/sslcerts.html
...
```

## Generate Self-signed trustable certificate

We still can keep simple use cases simple. The one-liner of today looks like follows:

```
openssl req -x509 -out $RUNTIME_SSL_CERT -keyout $RUNTIME_SSL_KEY -newkey rsa:2048 -nodes -sha256 -subj '/CN=api.exco.com' -extensions EXT -config <( printf "[dn]\nCN=api.exco.com\n[req]\ndistinguished_name=dn\n[EXT]\nbasicConstraints=critical,CA:TRUE,pathlen:1\nsubjectAltName=DNS:api.exco.com\nkeyUsage=digitalSignature
\nextendedKeyUsage=serverAuth")
```

The key features to observe are:
- both, key and certificate are generated
- critical, CA:TRUE basic constraint;
- keyUsage: digitalSignature;
- SAN name is used;
- extendedKeyUsage: serverAuth.
- RSA 2048 key length
- hash sha256

## openssl certificate details

Please, take your time to locate all components of the certificate in the openssl x509 command output.
```
openssl x509 -in $RUNTIME_SSL_CERT -text -noout

Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            ea:d0:a4:dd:b6:92:59:c7
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN = api.exco.com
        Validity
            Not Before: May 27 12:11:47 2020 GMT
            Not After : Jun 26 12:11:47 2020 GMT
        Subject: CN = api.exco.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                RSA Public-Key: (2048 bit)
                    39:45:0e:39:2a:7c:ed:93:0e:c7:f3:b8:0a:ec:02:
                    <snip>
                    ea:aa:43:35:af:40:f3:da:ee:c7:68:7f:89:8e:8c:
                    7e:f3
                Exponent: 65537 (0x10001)
        X509v3 extensions:
            X509v3 Subject Alternative Name:
                DNS:api.exco.com
            X509v3 Key Usage:
                Digital Signature
            X509v3 Extended Key Usage:
                TLS Web Server Authentication
    Signature Algorithm: sha256WithRSAEncryption
         2a:7b:22:91:1d:65:c5:e9:a2:a1:dc:da:c4:73:3c:1e:96:fe:
         <snip>
         53:0c:fe:aa
```


## Curl request with --cafile option

```
curl --cacert $RUNTIME_SSL_CERT https://$RUNTIME_HOST_ALIAS/ping -v --resolve "$RUNTIME_HOST_ALIAS:443:$RUNTIME_IP" --http1.1

```


## Hybrid Runtime Configuration Manifest virtualhost snippet

```
org: $ORG

virtualhosts:
  - name: default
    hostAliases:
      - "$RUNTIME_HOST_ALIAS"
    sslCertPath: $RUNTIME_SSL_CERT
    sslKeyPath: $RUNTIME_SSL_KEY
    routingRules:
      - paths:
        - /
        env: $ENV
```







