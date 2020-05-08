I used the following command to deploy the stack (in addition to readme instructions)

```
aws cloudformation create-stack \
    --stack-name smart-fans-stack \
    --template-url https://smart-fan-poc-us-east-1.s3.amazonaws.com/smart-product-solution/0.1.0/smart-product-solution.template \
    --capabilities CAPABILITY_IAM
```