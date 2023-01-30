The Amazon Elastic Block Store (Amazon EBS) Container Storage Interface (CSI) driver allows Amazon Elastic Kubernetes Service (Amazon EKS) clusters to manage the lifecycle of Amazon EBS volumes for persistent volumes.

The Amazon EBS CSI driver isn't installed when you first create a cluster. These instructions will allow you to install manually after an EKS cluster has been created.

Pre-requisites:
* eksctl
* AWS CLI

Set the following environment variables: 
* `REGION`
  * In lowercase
* `CLUSTER_NAME`
* `AWS_ACCOUNT_ID`
  * Can retrieve and set using `export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)`
* `EBS_CSI_DRIVER_ROLE`
  * e.g. "sanjay_EBS_CSI_Driver_Role"

Step 1:
```
eksctl utils associate-iam-oidc-provider --region=$REGION --cluster $CLUSTER_NAME --approve
```

Step 2:
```
export OIDC_ISSUER=$(aws eks describe-cluster --name $CLUSTER_NAME --region $REGION --query "cluster.identity.oidc.issuer" --output text | sed -e "s/^https:\/\///")
```

Step 3: Create trust-policy.json
```
cat > trust-policy.json << EOF
{
   "Version":"2012-10-17",
   "Statement":[
      {
         "Effect":"Allow",
         "Principal":{
            "Federated":"arn:aws:iam::${AWS_ACCOUNT_ID}:oidc-provider/${OIDC_ISSUER}"
         },
         "Action":"sts:AssumeRoleWithWebIdentity",
         "Condition":{
            "StringEquals":{
               "${OIDC_ISSUER}:aud": "sts.amazonaws.com",
               "${OIDC_ISSUER}:sub": "system:serviceaccount:kube-system:ebs-csi-controller-sa"
            }
         }
      }
   ]
}
EOF

```

Step 4:
```
aws iam create-role \
  --region $REGION \
  --role-name $EBS_CSI_DRIVER_ROLE \
  --assume-role-policy-document file://$(pwd)/trust-policy.json
```

To delete role:
`aws iam delete-role --region $REGION --role-name $EBS_CSI_DRIVER_ROLE`

Step 5:
```
aws iam attach-role-policy \
  --region $REGION \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --role-name $EBS_CSI_DRIVER_ROLE
```

To delete policy:
`aws iam detach-role-policy --region $REGION --role-name $EBS_CSI_DRIVER_ROLE --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy`

Step 6:
```
aws eks create-addon --cluster-name $CLUSTER_NAME --addon-name aws-ebs-csi-driver  --region $REGION \
  --service-account-role-arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/${EBS_CSI_DRIVER_ROLE}
```

To check the status of the EBC CSI driver add on in the cluster:
`aws eks describe-addon --cluster-name $CLUSTER_NAME --region $REGION --addon-name aws-ebs-csi-driver`