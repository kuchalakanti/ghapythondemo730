sudo apt install unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
#############################3

Install eksctl using below commands
```
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version

#####################################
eksctl create cluster \
--name vcube-krisha-cluster \
--version 1.32 \
--region ap-south-1 \
--nodegroup-name ng-1 \
--node-type t3.medium \
--nodes 1 \
--nodes-min 1 \
--nodes-max 3 
##########################################3

curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short --client

aws eks --region ap-south-1 update-kubeconfig --name vcube-krisha-cluster

################################################3

# kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


kubectl get svc -n argocd

kubectl edit svc argocd-server -n argocd  ### edit and delete clusterIP and change it to Loadbalancer

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
wX1QdJ3Sn77PjXRO

######################################

deploying app using argocd

Click on New app

a. create
b. Application name: gha-demo
    project name: default
	
c. automatic sync

d. repository url: githubrepo

e. REvision: main
f. path: k8s
g. clusterurl
 namespace: default
 
 click on create
 