Please execute the tutorial available here: https://ibm.github.io/helm101/Lab1/

First, to start off k8s locally, type `minikube start` to start up k8s.

Complete Labs 1 -3 (you can skip lab 4 and also skip lab 0).

For lab 1, note that since we are running Minikube locally you will have to run the command `minikube service guestbook` to view the actual application. It should automatically open up the application in a browser as well.

Note that you may have to specify the namespace additionally for some commands - so just remember to do a `-n <namespace>` at the end of the command.