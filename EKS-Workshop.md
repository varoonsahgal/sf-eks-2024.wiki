We will be running through the workshop starting here: 

https://www.eksworkshop.com/docs/introduction/setup/your-account/


* Note that we are all running through this lab in the same account.  As such, we need to give thing unique names to avoid naming conflicts.

* In this step https://www.eksworkshop.com/docs/introduction/setup/your-account/, When running this command: `aws cloudformation describe-stacks --stack-name eks-workshop-ide \
    --query 'Stacks[0].Outputs[?OutputKey==`Cloud9Url`].OutputValue' --output text` - be sure to change the stack name to something unique.  Like, `eks-workshop-<your-first-initial-last-name-here>`

* When querying for your Cloud9 name, replace the stack name with the name you used when you last created the stack, specifically in this command:  `aws cloudformation describe-stacks --stack-name eks-workshop-ide \
    --query 'Stacks[0].Outputs[?OutputKey==`Cloud9Url`].OutputValue' --output text`
