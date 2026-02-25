kube:test: 172.72.99.32  
kube1: 172.72.99.33  
kube2: 172.72.99.34  
kube3: 172.72.99.35  
172.72.99.36 - 40 websites
``` bash
#installing

sudo snap install microk8s --classic

sudo ufw allow in on cni0 && sudo ufw allow out on cni0
sudo ufw default allow routed
#make microk8s outside sudo
sudo usermod -aG microk8s $USER
sudo chown -f -R $USER ~/.kube

#add cluster
microk8s add-node

#check cluster
microk8s kubectl get nodes
# enable 
microk8s enable dns
microk8s enable dashboard
microk8s enable ingress
microk8s enable hostpath-storage
microk8s enable metallb
172.72.99.36-172.72.99.42
```

enable dashboard on loadbalancer ip  
microk8s kubectl -n kube-system edit svc kubernetes-dashboard
add 
type: LoadBalancer
and change the {} too the ip u want

when doing the metallb it will ask for ip's
to get the dashboard  

``` bash
microk8s kubectl describe secret -n kube-system microk8s-dashboard-token
```

this will show all pods

``` bash
microk8s kubectl get pods -A
```

task add ip to dns in host files
nano /etc/hosts  alss on ur own pc in C:\Windows\System32\drivers\etc\hosts

``` bash
172.72.99.36 dash-board.mine.local
172.72.99.37 Headlamp.mine.local
172.72.99.38 whoami.mine.local
172.72.99.39 sk-my-nginx.mine.local
172.72.99.40 app1.mine.local app2.mine.local app3.mine.local
172.72.99.41 Headlamp.mine.local
172.72.99.42 Scaler.mine.local
```

now i can https://dash-board.mine.local
# kubewall
now deploy kubewall
https://github.com/kubewall/kubewall/blob/main/charts/kubewall/templates/deployment.yaml

look at [here](/L5/Kubewall.yaml) for the yaml deploment.  
then u can curl the Loadbalancer ip.  

# whoami
[link](https://doc.traefik.io/traefik/setup/kubernetes/) docs
look at [here](/L5/whoami.yaml) for the yaml deploment.

to test if its working we can go into the cli of one of the nodes and curl the cluster ip.

``` bash
curl 10.152.183.24
```
response if working:
``` bash
Hostname: whoami-55dd44b4d9-srssv
IP: 127.0.0.1
IP: ::1
IP: 10.1.135.9
IP: fe80::fce6:f5ff:fe76:8055
RemoteAddr: 10.1.166.128:13212
GET / HTTP/1.1
Host: 10.152.183.24
User-Agent: curl/8.5.0
Accept: */*
```

Kubectl port-forward the pod to the public.  
``` bash
microk8s kubectl port-forward svc/whoami 8080:80 -n traefik-whoami
```
this will portforward all the trafic from this pc u run the command at curl http://localhost:8080 with forward it to one of the pods and returns a response.  
then for the node-port look at [here](/L5/whoami.yaml) for the config then we can curl **http://node-ip:30080**  
then for the LoadBalancer **http://172.72.99.38/** or **http://whoami.mine.local/**

to change it to more replica's edit this
``` bash
microk8s kubectl -n traefik-whoami edit svc whoami
```
or do it in the gui and update the file  
**microk8s kubectl scale deployment whoami --replicas=3 -n traefik-whoami**  
schema:
![alt text](whoami-1.png)

# Nginx-Configmap 

deploy nginx-config map [here](/L5/nginx/nginx-confgmap-index).  
deploy nginx pods with volume and service [here](/L5/nginx/nginx-confgmap.yaml)  
we can edit the config map and the webserver will auto update.

# Nginx-nfs
https://discuss.kubernetes.io/t/use-nfs-for-persistent-volumes-on-microk8s/19035
setup nfs-vm 
```
sudo apt install nfs-server
nano /etc/exports
/kube *(rw,sync,no_root_squash,no_subtree_check)
```
setup kube-nodes

```
sudo mkdir /kube
sudo apt install nfs-common -y
sudo mount -t nfs 172.72.99.32:/kube /kube
systemctl daemon-reload
```

create storage class that will read the nfs. [doc](/L5/nginx/nginx-nfs-PVC.yaml) this persistent storage will be used by the persistent volume claim what will be insite the namesapce that will be used to connect the pods to the nfs.  
[doc](/L5/nginx/nginx-nfs.yaml) pod,service,deploment  
now we can curl the loadbalancer ip and it will work

``` bash
curl http://sk-my-nginx.mine.local/
```

to deploy a yaml we can switch between both deploments the service is the same.

``` bash
#on node 1 we have 2 yaml files with the correct deploment to switch between.
microk8s kubectl apply -f nfs.yaml
microk8s kubectl apply -f configmap.yaml
```
# Nginx Ingress
so ingress is between the service and the apps
![alt text](3dffa682-nginx_jan22.png)

service/loadbalancer [doc](./nginx-ingress/nginx-ingress-service.yaml)  
as the only public-facing endpoint here we also declare waht ip we want of services and apps delivered to users outside your cluster.  
ingress controller  [doc](./nginx-ingress/nginx-Ingress.yaml)  
in here we can find the Daemonset that will make a pod on every node that ingress controller will connect to the loadbalancer and the ingress rule's
in the rules we can route specific url to specific pods/apps.  

app1 [doc](./nginx-ingress/nginx-Ingress-deploment-app1.yaml)  
app2 [doc](./nginx-ingress/nginx-Ingress-deploment-app2.yaml)  
app3 [doc](./nginx-ingress/nginx-Ingress-deploment-app3.yaml)  
the app's will read the html fill out of configmap [doc](./nginx-ingress/nginx-Ingress-configmap.yaml)  
each of the apps have there own sevice that are open too the insite of the cluster with a cluster ip. if u set this up u can curl the cluster ip insite a node.

with the Ingress rule-set we say when domain app1 get called it gets redirected to a service pointing to a pod running app1.

```
http://app1.mine.local/
http://app2and3.mine.local/app2/
http://app2and3.mine.local/app3/
```

# Ingress to all the other deployments
```
http://dashboard.final.local/#/login
http://kubewall.final.local/
http://my-nginx.final.local/
http://whoami.final.local/
```
these are all the yaml file to deploy it is built on top of [Ingress](./nginx-ingress/nginx-Ingress.yaml)

[dashboard](./ingress-to-the-rest/dashboard-ingress.yaml)  
[kubewall](./ingress-to-the-rest/kubewall-ingress.yaml)  
[whoami](./ingress-to-the-rest/whoami-ingress.yaml)  
[nginx](./ingress-to-the-rest/nginx-ingress.yaml)  

add cluster too lens

``` bash
microk8s kubectl config view --minify --raw
```
this wwill give u a config file like [this](./config.txt) put thhiss into the lesn app and change the ip.
put it in lens it will connect and show u the interface.  
![alt text](image.png)  
![alt text](image-1.png)  
here is octant
```
microk8s kubectl describe secret -n kube-system microk8s-dashboard-token
https://dash-board.mine.local/
http://172.72.99.37:7080/
http://kube-wall.mine.local:7080/


microk8s kubectl get -n traefik-whoami pods
microk8s kubectl get -n traefik-whoami 
microk8s kubectl scale deployment whoami -n traefik-whoami --replicas=5
ping the cluster ip in one of the nodes

kubectl scale deployment my-app --replicas=5
portforward:
microk8s kubectl port-forward svc/whoami 8080:80 -n traefik-whoami


microk8s kubectl apply -f nfs.yaml
microk8s kubectl apply -f configmap.yaml
http://sk-my-nginx.mine.local

http://app1.mine.local/
http://app2and3.mine.local/app2/
http://app2and3.mine.local/app3/

microk8s kubectl logs -n nginx-myapps nginx-myapp1-594556764c-sr8qh
microk8s kubectl logs -n nginx-myapps nginx-myapp2-5c9d6b87cc-lp2p4
microk8s kubectl logs -n nginx-myapps nginx-myapp3-6d97646b79-m4w5q
microk8s kubectl logs -n nginx-ingress nginx-ingress-controller-wrptl

http://dashboard.final.local/#/login
http://headlamp.final.local/
http://my-nginx.final.local/
http://whoami.final.local/


EXTRA
http://Headlamp.mine.local
http://Scaler.mine.local


while true; do curl -s http://172.72.99.42/ ; done
and watch the pods create
```


extra headlamp install app and container  
[Headlamp](./headlamp.yaml) 



Auto scaling horizontal pods
https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
https://www.server-world.info/en/note?os=Ubuntu_24.04&p=microk8s&f=10   


so how it works there is a metric-server that readss the cpu and ram ussage of the pods.
with a HorizontalPodAutoscaler we can read that and put rules on when to make more pods and when to destroy. [HPA](./Scaler/autoscaler.yaml) 
this is just an addon on an existing app with service. [Deploment](./Scaler/deploment.yaml) 
here i made a webbsite with [configmap](./Scaler/configmap.yaml) that is mounted in the pod to make a simple website

while true; do curl -s http://172.72.99.42/ ; done
microk8s kubectl describe hpa scaler-hpa -n scalers
microk8s kubectl delete pod scaler-hpa -n scaler