Welcome to the docker_kubernetes wiki!


* kubectl get all -n brie
* kubetl get ns
* kubectl get pods -n store-ops

get the name of the pods

* kubectl get deploy pod-name -o wide
* kubectl get events -n store-ops
* kubectl get secrets -n store-ops
* kubectl get sa -n store-ops
* kubectl patch serviceaccount default -p '{"imagePullSecrets": [{"name": "regcred"}]}' -n store-ops
* kubectl get deployements -n store-ops
 
get the name of the deployment

* scale up and down the replicas
  1. kubectl scale deployment dt-officetrax-consumer-2 --replicas=0 -n store-ops
* kubectl get pods -n store-ops -w
* kubectl logs dt-officetrax-consumer-2 -n store-ops
* kubectl describe pods dt-officetrax-consumer-2 -n store-ops -w
* kubectl describe po dt-officetrax-consumer-2 -n store-ops -w
* kubectl get pods -A
* kubectl delete pods tmp-shell -n default


