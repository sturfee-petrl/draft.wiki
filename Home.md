 /kind bug
**What happened**:

Cert-manager can't set ACME verification path if an ingress configuration have custom paths on google cloud.

I have 2 load balancers on the first image. **1** require a custom forwarding rule. **2** don't have custom rules.

![](https://raw.githubusercontent.com/sturfee-petrl/draft/master/12.png)


#### 1
```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: development-developer-portal-ingress
  annotations:
    kubernetes.io/ingress.global-static-ip-name: development-developer-portal
spec:
  backend:
    serviceName: development-developer-portal-service
    servicePort: 80
  rules:
    - host: example.com
    - http:
        paths:
          - path: /api/*
            backend:
              serviceName: development-developer-portal-service
              servicePort: 4545
  tls:
  - secretName: development-developer-portal-tls
    hosts:
       example.com
```

When I create cert request :collision::collision:**I see that there are a http acme solver but it doesn't have forward rule**. :collision::collision:
I wait for 40 min 2 times. It've never caught certs. 

![](https://raw.githubusercontent.com/sturfee-petrl/draft/master/1.png)

#### 2
```yaml 
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: development-sdk-ingress
  annotations:
    kubernetes.io/ingress.global-static-ip-name: development-sdk
spec:
  backend:
    serviceName: development-sdk-service
    servicePort: 4747
  tls:
  - secretName: development-sdk-tls
    hosts:
    - example.com
```
![](https://raw.githubusercontent.com/sturfee-petrl/draft/master/2.png)


**What you expected to happen**:

Custom rules and acme challenge rules present at the same time.

**How to reproduce it (as minimally and precisely as possible)**:

I used **[this tutorial](https://github.com/ahmetb/gke-letsencrypt)**
Create custom rule for **[this yaml](https://github.com/ahmetb/gke-letsencrypt/blob/master/yaml/sample-ingress.yaml)** as 
```yaml

spec:
  backend:
    serviceName: helloweb-backend
    servicePort: 8080
  rules:
    - host: example.com
    - http:
        paths:
          - path: /api/*
            backend:
              serviceName: helloweb-backend
              servicePort: 8080

```
It should reproduce it.

**Anything else we need to know?**:

**Environment**:
- Kubernetes version (use `kubectl version`):
```
Client Version: version.Info{Major:"1", Minor:"11", GitVersion:"v1.11.1", GitCommit:"b1b29978270dc22fecc592ac55d903350454310a", GitTreeState:"clean", BuildDate:"2018-07-17T18:53:20Z", GoVersion:"go1.10.3", Compiler:"gc", Platform:"linux/amd64"}
Server Version: version.Info{Major:"1", Minor:"9+", GitVersion:"v1.9.7-gke.3", GitCommit:"9b5b719c5f295c99de68ffb5b63101b0e0175376", GitTreeState:"clean", BuildDate:"2018-05-31T18:32:23Z", GoVersion:"go1.9.3b4", Compiler:"gc", Platform:"linux/amd64"}
```
- Cloud provider or hardware configuration**:
google cloud
- Install tools:
helm
- Others:

## Work around

* 1. Create ingress without custom rules
* 2. Request certs
* 3. Create ingress with certs and custom rules

## Question
I think autoupdate for certs will not work with http acme challenge endpoint?
