aws --version
aws configure # paste your access key and secret key, region ap-southeast-2, output json
aws sts get-caller-identity
aws configure get region

# Git Bash only: stop it from turning /aws/... and /dev/... into Windows paths

echo 'export MSYS_NO_PATHCONV=1' >> ~/.bashrc
echo 'export AWS_DEFAULT_REGION=ap-southeast-2' >> ~/.bashrc
source ~/.bashrc

# A small file that remembers every AWS ID we create, so we can clean up later

: > ~/triage-lab.env
save() {
if [ -z "${!1}" ] || [ "${!1}" = "None" ]; then echo "ERROR: $1 is empty. Fix the command above before going on."; return 1; fi
  echo "export $1=${!1}" >> ~/triage-lab.env; echo "saved $1=${!1}"
}

NETWORK VPC, IGW, SUBNETS

VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=triage-vpc}]' \
 --query Vpc.VpcId --output text); save VPC_ID
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'

IGW_ID=$(aws ec2 create-internet-gateway \
 --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=triage-igw}]' \
 --query InternetGateway.InternetGatewayId --output text); save IGW_ID
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

SUBNET_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 --availability-zone ap-southeast-2a \
 --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=triage-public-a},{Key=kubernetes.io/role/elb,Value=1}]' \
 --query Subnet.SubnetId --output text); save SUBNET_A

SUBNET_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.2.0/24 --availability-zone ap-southeast-2b \
 --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=triage-public-b},{Key=kubernetes.io/role/elb,Value=1}]' \
 --query Subnet.SubnetId --output text); save SUBNET_B

aws ec2 modify-subnet-attribute --subnet-id $SUBNET_A --map-public-ip-on-launch

aws ec2 modify-subnet-attribute --subnet-id $SUBNET_B --map-public-ip-on-launch

RT_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID \
 --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=triage-public-rt}]' \
 --query RouteTable.RouteTableId --output text); save RT_ID

aws ec2 create-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $SUBNET_A

aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $SUBNET_B

cat ~/triage-lab.env

IAM role, Key pair, security group and EC2

# 1. IAM role for the EC2 workstation (lab only: AdministratorAccess)

aws iam create-role --role-name triage-workstation-role \
 --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' \
 --query Role.Arn --output text

aws iam attach-role-policy --role-name triage-workstation-role \
 --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

aws iam create-instance-profile --instance-profile-name triage-workstation-role

aws iam add-role-to-instance-profile --instance-profile-name triage-workstation-role \
 --role-name triage-workstation-role
sleep 15 # IAM needs a few seconds before EC2 can use the new profile

# 2. Key pair in PuTTY format (.ppk)

mkdir -p ~/keys

aws ec2 create-key-pair --key-name triage-key --key-type rsa --key-format ppk \
 --query KeyMaterial --output text > ~/keys/triage-key.ppk

ls -l ~/keys/triage-key.ppk

# 3. Security group: SSH and port 8000 only from your own IP

MY_IP=$(curl -s https://checkip.amazonaws.com); echo "My IP: $MY_IP"

SG_ID=$(aws ec2 create-security-group --group-name triage-workstation-sg \
 --description "TriageOps workstation" --vpc-id $VPC_ID --query GroupId --output text); save SG_ID

aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr $MY_IP/32

aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 8000 --cidr $MY_IP/32

# Optional: also allow the console "Connect" button (EC2 Instance Connect uses AWS IPs, not yours)

PL_ID=$(aws ec2 describe-managed-prefix-lists \
 --filters Name=prefix-list-name,Values=com.amazonaws.ap-southeast-2.ec2-instance-connect \
 --query 'PrefixLists[0].PrefixListId' --output text)

aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --ip-permissions "IpProtocol=tcp,FromPort=22,ToPort=22,PrefixListIds=[{PrefixListId=$PL_ID}]"

# 4. Latest Amazon Linux 2023 image, then launch the workstation WITH the role attached

AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
 --query Parameter.Value --output text); echo "AMI: $AMI_ID"

INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t3.micro \
 --key-name triage-key --subnet-id $SUBNET_A --security-group-ids $SG_ID \
 --iam-instance-profile Name=triage-workstation-role \
 --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=20,VolumeType=gp3}' \
 --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=triage-workstation}]' \
 --query 'Instances[0].InstanceId' --output text); save INSTANCE_ID

aws ec2 wait instance-running --instance-ids $INSTANCE_ID

aws ec2 describe-instances --instance-ids $INSTANCE_ID \
 --query 'Reservations[0].Instances[0].[State.Name,SecurityGroups[0].GroupName,IamInstanceProfile.Arn]' --output text

PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
 --query 'Reservations[0].Instances[0].PublicIpAddress' --output text); save PUBLIC_IP

Connect with PuTTY and check the role
Open PuTTY.
Session: Host Name ec2-user@<PUBLIC_IP> (run echo $PUBLIC_IP in Git Bash), port 22.
Connection > SSH > Auth > Credentials: Private key file = triage-key.ppk from your keys folder (in Windows: C:\Users\<you>\keys\triage-key.ppk).
Back to Session, Saved Sessions name triage-workstation, click Save, then Open. Accept the host key.
To paste into PuTTY: right click.

aws configure set region ap-southeast-2

aws sts get-caller-identity

TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/; echo
