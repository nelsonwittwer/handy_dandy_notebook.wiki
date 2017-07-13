## Get Pods

In order to work with a specific pod (tail, ssh, etc), first you need to get a list of the pods.

`kubectl -n malone-stage get pods`

## Tail Pod

`kubectl -n malone-stage log -f malone-stage-web-207153254-tvhb4`

## SSH Pod

`kubectl exec -it malone-stage/malone-stage-web-207153254-tvhb4 bash`