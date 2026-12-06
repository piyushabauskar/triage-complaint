1. Stop your EC2 instance
   Run these commands in Git Bash:
   source ~/triage-lab.env

aws ec2 stop-instances --instance-ids $INSTANCE_ID

aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID

2. Verify:
   aws ec2 describe-instances --instance-ids $INSTANCE_ID \
    --query 'Reservations[0].Instances[0].State.Name' \
    --output text

Expected output:
stopped

Your EBS disk and installed files remain intact. 3. Resume your work later
When you're ready:
source ~/triage-lab.env

aws ec2 start-instances --instance-ids $INSTANCE_ID

aws ec2 wait instance-running --instance-ids $INSTANCE_ID

Get your new public IP:
aws ec2 describe-instances --instance-ids $INSTANCE_ID \
 --query 'Reservations[0].Instances[0].PublicIpAddress' \
 --output text

Important
Your public IP will generally change when you stop and restart the instance. You'll need to use the new IP to SSH into it.
