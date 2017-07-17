## Get Pods

In order to work with a specific pod (tail, ssh, etc), first you need to get a list of the pods.

`kubectl -n malone-stage get pods`

## Tail Pod

`kubectl -n [container] log -f [pod]`

## SSH Pod

`kubectl -n [container] exec [pod] -i -t bash`

## Rails C

`kubectl -n [container] exec [pod] -i -t /runner/init rails c`