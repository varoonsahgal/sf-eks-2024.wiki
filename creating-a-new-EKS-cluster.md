For those of you who were unable to run the command `prepare-environment exposing/load-balancer` yesterday, you will need to recreate your clusters with a shorter name.  You can connect to your Cloud9 instance by going to https://us-west-2.console.aws.amazon.com/cloud9control/home?region=us-west-2#/ and then clicking on the link that says "Open".

Once inside the Cloud9 environment, you can run this command - please substitute a short version of your name: `export EKS_CLUSTER_NAME=eks-<your-name>`

Then, run this command: 

```
curl -fsSL https://raw.githubusercontent.com/aws-samples/eks-workshop-v2/stable/cluster/eksctl/cluster.yaml | \
envsubst | eksctl create cluster -f -
```

Give it 20 minutes to re-create your cluster.


Then, you can go ahead and do this lab and re-run the command `prepare-environment exposing/load-balancer`: https://www.eksworkshop.com/docs/fundamentals/exposing/loadbalancer/

It should run successfully this time around since your cluster name is shorter.