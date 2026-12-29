Elasticsearch on Kubernetes with Argo CD

Single-node Elasticsearch 9.5.9 deployed to a kubeadm cluster (1 control plane, 2 workers) on AWS EC2, using GitOps with Argo CD.

Lab setup only: security is disabled and data is not persistent.

Flow
GitHub (elasticsearch/elasticsearch.yaml) -> Argo CD -> namespace "elastic"
Prerequisites
A running Kubernetes cluster with kubectl access
Argo CD installed in the argocd namespace
A worker node with at least 2 GiB of free memory
Repository layout
elasticsearch/
  elasticsearch.yaml   # Deployment and ClusterIP Service
Configuration
Setting	Value
Image	docker.elastic.co/elasticsearch/elasticsearch:9.5.9
Mode	single-node
JVM heap	1 GiB
Memory request / limit	2 GiB
Service	ClusterIP, port 9200
Storage	emptyDir
Deploy with Argo CD

Click + NEW APP and enter:

Field	Value
Application Name	elasticsearch
Project	default
Sync Policy	Automatic, with Prune and Self Heal
Sync Option	Auto-Create Namespace
Repository URL	https://github.com/Nadeem4054/k8s-notes-project.git
Revision	HEAD
Path	elasticsearch
Cluster URL	https://kubernetes.default.svc
Namespace	elastic
Verify
bash
kubectl get pods,svc -n elastic
kubectl exec -n elastic deploy/elasticsearch -- curl -s localhost:9200
kubectl exec -n elastic deploy/elasticsearch -- curl -s "localhost:9200/_cluster/health?pretty"
Quick test
bash
kubectl exec -n elastic deploy/elasticsearch -- curl -s -X POST \
  "localhost:9200/notes/_doc?refresh=true" \
  -H "Content-Type: application/json" \
  -d '{"title":"first note","author":"Nadeem"}'

kubectl exec -n elastic deploy/elasticsearch -- curl -s \
  "localhost:9200/notes/_search?q=author:Nadeem&pretty"

On a single node the notes index shows yellow health, because its replica shard has no second node to run on. This is expected.

Troubleshooting
bash
kubectl describe pod -n elastic -l app=elasticsearch
kubectl logs -n elastic deploy/elasticsearch --tail=50
Symptom	Likely cause
Pending	Not enough free memory on the workers
ImagePullBackOff	Wrong image tag, no network, or disk full
OOMKilled	Memory limit too low for the heap
Limitations
Do not expose port 9200 publicly, because authentication is off.
Data is lost when the pod is replaced. Use a PersistentVolume to keep it.
Cleanup

Delete the elasticsearch application in Argo CD, then:

bash
kubectl delete namespace elastic
