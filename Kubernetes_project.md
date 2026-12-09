## Kubernetes 

This is a document of what I did to learn Kubernetes and understand how they work in a real enterprise environment I want to test locally before I try it out in AWS as EKS service 

## Set-up

For this project I'm running it local on my windows laptop and using a WSL2 (ubuntu) in my windows environment. After installing WSL2 in PowerShell I install the ubuntu application from the windows store and installed the Docker Desktop engine. For CLI tooling I downloaded kubectl to speak to Kubernetes api and got kind to orchestrate a multi-node Kubernetes clusters as Docker containers 

To make sure everything is working I check the version 
batman@LAPTOP-EP6J64MO:~$ kubectl version --client
Client Version: v1.36.3
Kustomize Version: v5.8.1
batman@LAPTOP-EP6J64MO:~$ kind --version
kind version 0.23.0
batman@LAPTOP-EP6J64MO:~$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

## Cluster Time 

In this part I am testing deploying containerized microservices to a multi-node Kubernetes cluster down below we made a yaml file with one control plane and three worker nodes the control node acts as a brain making decisions and managing cluster state and the worker nodes are the muscle running the application containers 

 GNU nano 7.2                  kind-cluster.yaml *
kind: Cluster
apiVersion: kind.x-k8s.io.v1alphna4
nodes:
- role: control-plane
- role: worker
- role: worker
- role: worker

batman@LAPTOP-EP6J64MO:~$ kind create cluster --name sec-lab --config kind-cluster.yaml
Creating cluster "sec-lab" ...
 ✓ Ensuring node image (kindest/node:v1.30.0) 🖼
 ✓ Preparing nodes 📦 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-sec-lab"
You can now use your cluster with:

kubectl cluster-info --context kind-sec-lab

Thanks for using kind! 

## Control Node (Control Plane)
I used the kind api to managed the Kubernetes cluster on my local computer using docker containers as the cluster nodes instead of virtual machines 

batman@LAPTOP-EP6J64MO:~$ kubectl get nodes -o wide
NAME                    STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION                      CONTAINER-RUNTIME
sec-lab-control-plane   Ready    control-plane   81s   v1.30.0   172.18.0.4    <none>        Debian GNU/Linux 12 (bookworm)   6.18.33.2-microsoft-standard-WSL2   containerd://1.7.15
sec-lab-worker          Ready    <none>          57s   v1.30.0   172.18.0.3    <none>        Debian GNU/Linux 12 (bookworm)   6.18.33.2-microsoft-standard-WSL2   containerd://1.7.15
sec-lab-worker2         Ready    <none>          57s   v1.30.0   172.18.0.2    <none>        Debian GNU/Linux 12 (bookworm)   6.18.33.2-microsoft-standard-WSL2   containerd://1.7.15
sec-lab-worker3         Ready    <none>          57s   v1.30.0   172.18.0.5    <none>        Debian GNU/Linux 12 (bookworm)   6.18.33.2-microsoft-standard-WSL2   containerd://1.7.15

So we have just made a 3 node cluster called sec-lab there is 1 control-plane node and 3 worker nodes 



batman@LAPTOP-EP6J64MO:~$ kubectl get pods -n kube-system
NAME                                            READY   STATUS    RESTARTS   AGE
coredns-7db6d8ff4d-q9wxv                        1/1     Running   0          9m45s
coredns-7db6d8ff4d-txzrl                        1/1     Running   0          9m45s
etcd-sec-lab-control-plane                      1/1     Running   0          10m
kindnet-68lfm                                   1/1     Running   0          9m40s
kindnet-7k9d4                                   1/1     Running   0          9m40s
kindnet-czhs8                                   1/1     Running   0          9m45s
kindnet-j2j9w                                   1/1     Running   0          9m40s
kube-apiserver-sec-lab-control-plane            1/1     Running   0          10m
kube-controller-manager-sec-lab-control-plane   1/1     Running   0          10m
kube-proxy-dht2k                                1/1     Running   0          9m40s
kube-proxy-fp8pn                                1/1     Running   0          9m40s
kube-proxy-n7chk                                1/1     Running   0          9m45s
kube-proxy-zwmr8                                1/1     Running   0          9m40s
kube-scheduler-sec-lab-control-plane            1/1     Running   0          10m



## Testing a workload 
After launching the cluster I wanted to test a workload and see how Kubernetes deployment works down below is a configuration of two NGINX web servers that uses worker nodes to run this application 

apiVersion: apps/v1
kind: Deployment
metadata:
  name: security-test-web
  labels:
    app: test-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: test-web
  template:
    metadata:
      labels:
        app: test-web
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
batman@LAPTOP-EP6J64MO:~$ kubectl apply -f test-app.yaml
deployment.apps/security-test-web created
batman@LAPTOP-EP6J64MO:~$ kubectl get pods -o wide
NAME                                 READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE   READINESS GATES
security-test-web-7fcd77666f-82kp8   1/1     Running   0          20s   10.244.3.2   sec-lab-worker    <none>           <none>
security-test-web-7fcd77666f-v4msw   1/1     Running   0          20s   10.244.2.2   sec-lab-worker3   <none>           <none>
batman@LAPTOP-EP6J64MO:~$ kubectl rollout status deployment/security-test-web
deployment "security-test-web" successfully rolled out


In the pods they use Deployment manage: ReplicaSet to ensure availavility is up with zero downtime even during updates 


## Service Test
With the NGINX web server running on worker nodes I configured a ClusterIP service to route traffic across POD IP addresses and tested the service using a curl HTTP request to tested control-plane by termination a live pod instance 

batman@LAPTOP-EP6J64MO:~$ cat <<EOF > test-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: security-test-svc
spec:
  type: ClusterIP
  selector:
    app: test-web
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
EOF

The Pod IP's change upon restart. The service provides a fixed internal virtual IP and DNS name with automatic round-robin load balancing 


batman@LAPTOP-EP6J64MO:~$ kubectl apply -f test-service.yaml
service/security-test-svc created
batman@LAPTOP-EP6J64MO:~$ kubectl get svc security-test-svc
NAME                TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
security-test-svc   ClusterIP   10.96.158.92   <none>        80/TCP    22s
batman@LAPTOP-EP6J64MO:~$ kubectl run curl-test --image=curlimages/curl --rm -it -- restart=Never -- curl http://security-test-svc
curl: (3) URL rejected: Bad hostname
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
curl: (6) Could not resolve host: curl
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
Session ended, resume using 'kubectl attach curl-test -c curl-test -n default -i -t' command
pod "curl-test" deleted from default namespace


batman@LAPTOP-EP6J64MO:~$ kubectl get pods
NAME                                 READY   STATUS    RESTARTS   AGE
security-test-web-7fcd77666f-82kp8   1/1     Running   0          7m54s
security-test-web-7fcd77666f-v4msw   1/1     Running   0          7m54s
batman@LAPTOP-EP6J64MO:~$ kubectl delete pod security-test-web-7fcd77666f-82kp8
pod "security-test-web-7fcd77666f-82kp8" deleted from default namespace
batman@LAPTOP-EP6J64MO:~$ kubectl delete pod security-test-web-7fcd77666f-v4msw
pod "security-test-web-7fcd77666f-v4msw" deleted from default namespace
batman@LAPTOP-EP6J64MO:~$ kubectl get pods -w
NAME                                 READY   STATUS    RESTARTS   AGE
security-test-web-7fcd77666f-hrv45   1/1     Running   0          25s
security-test-web-7fcd77666f-r6mbg   1/1     Running   0          7s
^Cbatman@LAPTOP-EP6J64MO:~$

This is where I deleted the pods to validate that the kube-controller-manager detects a problem between the current state and the desired state and immediately replaces the problem 

