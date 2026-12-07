mkdir -p ~/triage && cd ~/triage
CLUSTER=triageops-eks

# Pre-check 1: find the subnets of THIS workstation's VPC by their Name tag. Never reuse old IDs.

TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")

MAC=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/mac)

VPC_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/network/interfaces/macs/$MAC/vpc-id)

SUBNET_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=triage-public-a --query 'Subnets[0].SubnetId' --output text)

SUBNET_B=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=triage-public-b --query 'Subnets[0].SubnetId' --output text)

echo "VPC=$VPC_ID  SUBNET_A=$SUBNET_A SUBNET_B=$SUBNET_B" # all three filled in, none says None

# Pre-check 2: no cluster and no leftover eksctl stacks

eksctl get cluster --region ap-southeast-2

aws cloudformation list-stacks \
 --query "StackSummaries[?starts_with(StackName,'eksctl-') && StackStatus!='DELETE_COMPLETE'].[StackName,StackStatus]" \
 --output table
