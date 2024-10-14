1. First off, we will setup a virtual machine which comes with a lot of software including the AWS CLI, Helm, Terraform, Minikube, and Docker.
Open an incognito window in Chrome, and navigate to `https://labs.datacouch.io/pluralsight/`.  Be sure to `allow` the clipboard access when asked so that you can copy between your host machine and the virtual machine. 

2. Log in to the virtual machine with credentials from the instructor.

3.  Next, we will authenticate the VM with our AWS credentials so that it can communicate with our AWS accounts. Open up a terminal window and then type `aws configure`.  Then it will prompt you for an access key and secret access - the instructor will provide those things.  After, it will ask you for the region, which is `us-west-2` and then output format, which is `json`.

**Please be sure to store your aws access keys somewhere locally like notepad - you never want to store your aws keys in a public place like Github**

4. Now, we have authenticated, but how do we validate that it actually worked?  For this you can run:

```shell
aws sts get-caller-identity
```

This command will tell you if you have successfully authenticated and will respond with a JSON response with your AWS id.




# Setting up an EKS Cluster


5. Navigate here: https://www.eksworkshop.com/docs/introduction/setup/your-account/

Then, click on the link that says "Launch" next to the `us-west-2` region.  

Then, a form will pop up that looks like this:
 
<img width="999" alt="Screenshot 2024-08-27 at 2 47 44 PM" src="https://github.com/user-attachments/assets/ceca4799-c087-41e3-a1e6-cacde2245a52">

You will only need to change 2 fields - leave all the other defaults alone:

1. For the `Stack name`, go ahead and append in a unique name with your first initial and last name and then some numbers - for example - `eks-workshop-ide-jsmith292`.

2. And, for the `Cloud9Subnet` put in `subnet-01e1adc13cfc8cded`.

Then, check the box on the bottom and Create the stack - the bottom should look something like this:



<img width="815" alt="Screenshot 2024-09-10 at 9 46 48 AM" src="https://github.com/user-attachments/assets/4e0a9749-6e17-4271-a7da-ce318ca71430">

3.  You will then see a couple of CloudFormation stacks that will take about 5 minutest to create the IDE that we will later use to create clusters.  To find the link to the cloud 9 IDE, follow the instructions further down here: https://www.eksworkshop.com/docs/introduction/setup/your-account/

4. Once you have the link to your Cloud9 IDE, you can now create an EKS cluster inside your Cloud9 IDE.  We will use eksctl to create the EKS cluster per the instructions here: https://www.eksworkshop.com/docs/introduction/setup/your-account/using-eksctl

> IMPORTANT  When setting up the Cluster name, be sure to change it to something unique - so do NOT run this command: `export 
> EKS_CLUSTER_NAME=eks-workshop`.  INSTEAD, you will want to name the cluster something unique, so this is an example: `export 
> EKS_CLUSTER_NAME=eks-your-name-here`.   Please be sure to keep the length of the cluster name as short as possible while also being unique, > otherwise you will run into errors later if it's too long.


Eksctl is an IaC tool that is written in Go and uses CloudFormation (which is IaC that is AWS-native unlike Terraform which can be used with any cloud provider) behind the scenes.

It will take about 20 minutes for your cluster to become ready, so we will do something in the meantime instead of waiting for our cluster creation to complete.

**Note - please be sure NOT to run through the cleanup steps on that page, as that is something we will do at the end of the class!**


<!--

Also, you should have your Pluralsight virtual machine open.  You will run the commands inside a terminal window in the VM.


**Instead** of Cloudshell, you will run the commands inside a terminal window of your Pluralsight virtual machine - where you should already be authenticated with the AWS CLI.  

Before running this command: `aws cloudformation deploy --stack-name eks-workshop-ide \
    --template-file ./eks-workshop-ide-cfn.yaml \
    --parameter-overrides RepositoryRef=stable \
    --capabilities CAPABILITY_NAMED_IAM`

Be sure to change the stack-name to something unique - like `<your-name>-eks-workshop-ide` - this is because we are using a shared account we will run into naming conflicts.


Also, be sure to be consistent with the stack name that you used for this command as well:

`aws cloudformation describe-stacks --stack-name eks-workshop-ide \
    --query 'Stacks[0].Outputs[?OutputKey==`Cloud9Url`].OutputValue' --output text`

What do these commands do?  They setup a Cloud9 instance, which is basically an IDE in the AWS cloud that we will use to run through various exercises.

6. Once your Cloud9 instance is ready, you can then use eksctl to setup a cluster: https://www.eksworkshop.com/docs/introduction/setup/your-account/using-eksctl.  

**Important!:** Before running this command `export EKS_CLUSTER_NAME=eks-workshop`, change the cluster name to something unique since we are in a shared account - you can put your name in front, so something like this would work: `export EKS_CLUSTER_NAME=<yourname>-eks-workshop`.


Eksctl is an IaC tool that is written in Go and uses CloudFormation (which is IaC that is AWS-native unlike Terraform which can be used with any cloud provider) behind the scenes.

It will take about 20 minutes for your cluster to become ready, so we will do something in the meantime instead of waiting for our cluster creation to complete.

**Note - please be sure NOT to run through the cleanup steps on that page, as that is something we will do at the end of the class!**
-->

