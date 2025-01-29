<html><head></head><body><h1><strong>Step-by-Step Guide: Adding an IAM User to an Amazon EKS Cluster Using <code inline="">eksctl</code></strong></h1>
<p>This guide will walk you through using <code inline="">eksctl</code> to grant an <strong>IAM user</strong> administrative access to an <strong>Amazon EKS cluster</strong>.</p>
<hr>
<h2><strong>Objective</strong></h2>
<p>We are using <code inline="">eksctl</code> to <strong>map an IAM user to Kubernetes RBAC (Role-Based Access Control)</strong> so that the user can interact with the EKS cluster. Specifically, we will:
✅ <strong>Grant admin privileges</strong> to an IAM user (<code inline="">student-lab-23</code>).<br>
✅ <strong>Map the IAM user to Kubernetes RBAC</strong> so that <code inline="">kubectl</code> commands will work.<br>
✅ <strong>Add the user to the Kubernetes <code inline="">system:masters</code> group</strong>, giving them full administrative rights.</p>
<hr>
<h2><strong>Prerequisites</strong></h2>
<p>Before running this command, ensure that:</p>
<ul>
<li>✅ You have the <strong>AWS CLI</strong> installed and configured.</li>
<li>✅ You have <strong>eksctl</strong> installed (<code inline="">eksctl</code> is the CLI tool for managing EKS clusters).</li>
<li>✅ You have <strong>administrator access</strong> to the EKS cluster.</li>
<li>✅ You know the <strong>IAM user ARN</strong> (<code inline="">arn:aws:iam::962804699607:user/student-lab-23</code> in this case).</li>
<li>✅ The EKS cluster is already set up and running.</li>
</ul>
<hr>
<h2><strong>Step 1: Run the Command</strong></h2>
<pre><code class="language-bash">eksctl create iamidentitymapping \
  --cluster eks-workshop-vs1 \
  --region us-west-2 \
  --arn arn:aws:iam::962804699607:user/student-lab-23 \
  --group system:masters \
  --username eks-admin
</code></pre>
<hr>
<h2><strong>Step 2: Breakdown of Each Line</strong></h2>

Command Line | Explanation
-- | --
eksctl create iamidentitymapping | This is the eksctl command to map an IAM identity (user or role) to Kubernetes RBAC. We are creating a new identity mapping.
--cluster eks-workshop-vs1 | Specifies the EKS cluster name to which we are granting access. Here, the cluster is named eks-workshop-vs1.
--region us-west-2 | Defines the AWS region where the cluster is located. We are working in us-west-2 (Oregon).
--arn arn:aws:iam::962804699607:user/student-lab-23 | The IAM user ARN that we are mapping. This user (student-lab-23) will be granted access to the EKS cluster.
--group system:masters | Assigns the IAM user to the system:masters group. This is the Kubernetes admin group, granting full control over the cluster.
--username eks-admin | The username that the IAM user will be assigned inside Kubernetes. In this case, student-lab-23 will be recognized as eks-admin in Kubernetes.


You can validate that this worked by running this command:

```
kubectl get configmap -n kube-system aws-auth -o yaml
```

<h3>🎯 <strong>Final Outcome</strong></h3>
<ul>
<li><code inline="">student-lab-23</code> can now <strong>fully manage</strong> the EKS cluster as an admin.</li>
<li>The user can <strong>deploy applications, manage nodes, and configure RBAC</strong> using <code inline="">kubectl</code>.</li>
<li>No manual edits to <code inline="">aws-auth</code> ConfigMap were needed—<strong>eksctl handled everything</strong>.</li>
</ul>
</body></html>