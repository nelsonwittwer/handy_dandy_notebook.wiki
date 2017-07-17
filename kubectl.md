## Get Pods

In order to work with a specific pod (tail, ssh, etc), first you need to get a list of the pods.

`kubectl -n malone-stage get pods`

## Tail Pod

`kubectl -n malone-stage log -f malone-stage-web-asdfasdfasdf`

## SSH Pod

`kubectl -n zuul-stage exec zuul-stage-worker-1asdfasdf-asdfasdf -i -t bash`

## Rails C

`kubectl -n malone-stage exec malone-stage-web-asdfasdfasdf -i -t /runner/init rails c`