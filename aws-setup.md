# AWS Setup, IAM User, CLI Configuration & EC2 Deployment

**Platform:** AWS  
**Local machine:** Windows 11  
**AWS CLI:** 2.40.0  
**Project:** Hold My Coffee  
**Region:** Asia Pacific (Sydney) – `ap-southeast-2`

---

# 1. AWS Account and Project Setup

## 1.1 Access AWS

1. Visit https://settings.aws.com
2. Sign in using your AWS account authentication method.
3. Open the project `Hold My Coffee`.
4. Click **Open AWS console**.

Our AWS project configuration:

| Property       | Value                 |
| -------------- | --------------------- |
| Project name   | Hold My Coffee        |
| AWS Account ID | `82*********7`        |
| Project region | `ap-southeast-2`      |
| Region name    | Asia Pacific (Sydney) |

**Important:** This is an AWS Projects account. We access the console through the project's Open AWS console option rather than relying on a separate IAM console login.

---

# 2. Create an IAM User

IAM (Identity and Access Management) allows us to create users and control their access to AWS resources.

We created an IAM user named:

```text
fde-lab-user
```

### Steps

1. Open AWS Console.
2. Search for **IAM**.
3. Navigate to **Users**.
4. Click **Create user**.
5. Enter the username:

```text
fde-lab-user
```

6. Complete the user creation process.
7. Assign the permissions required for the AWS services you intend to use.

**Note:** IAM permissions must allow the operations required by your workflow. Avoid granting unrestricted administrator access unnecessarily.

### Important distinction

Our IAM user is used for programmatic access through AWS CLI. We use the AWS Projects console entry point for browser-based console access.

---

# 3. Create IAM Access Keys

Access keys allow AWS CLI to authenticate programmatically as the IAM user.

### Steps

1. Open **IAM → Users**.
2. Select `fde-lab-user`.
3. Open the **Security credentials** tab.
4. Find the **Access keys** section.
5. Click **Create access key**.
6. Select the use case appropriate for your CLI setup (Command Line Interface).
7. Confirm the recommendation.
8. Click **Create access key**.

AWS generates two credentials:

| Credential        | Purpose                                    |
| ----------------- | ------------------------------------------ |
| Access Key ID     | Identifies the IAM access key              |
| Secret Access Key | Authenticates requests made using that key |

### Download credentials

Download the CSV file containing the access key credentials.

Example:

```text
Access key ID: AKIAxxxxxxxxxxxx
Secret access key: xxxxxxxxxxxxxxxxxxxxxxxxx
```

**Important security practices:**

- Download and securely store the CSV.
- The Secret Access Key is displayed only when initially created.
- Never share the credentials.
- Never commit credentials to GitHub.
- Never paste access keys into source code.
- If a key is compromised, deactivate and rotate it immediately.

The CSV is a credential backup, not necessarily a console sign-in URL.

---

# 4. Install and Configure AWS CLI on Windows

AWS CLI allows us to interact with AWS services directly from the terminal.

## 4.1 Verify AWS CLI installation

Open Windows Command Prompt.

Run:

```cmd
aws --version
```

Our output:

```text
aws-cli/2.40.0 Python/3.14.8 Windows/11 exe/AMD64
```

If AWS CLI is not installed, download it from:

https://awscli.amazonaws.com/AWSCLIV2.msi

Install and reopen Command Prompt.

## 4.2 Configure AWS CLI

Run:

```cmd
aws configure
```

AWS CLI prompts for four values.

| Prompt                | Value                            |
| --------------------- | -------------------------------- |
| AWS Access Key ID     | Your generated Access Key ID     |
| AWS Secret Access Key | Your generated Secret Access Key |
| Default region name   | `ap-southeast-2`                 |
| Default output format | `json`                           |

Example:

```text
AWS Access Key ID [None]: AKIAxxxxxxxxxxxx
AWS Secret Access Key [None]: ****************
Default region name [None]: ap-southeast-2
Default output format [None]: json
```

Credentials are stored locally in:

```text
C:\Users\piyus\.aws\credentials
```

Configuration is stored in:

```text
C:\Users\piyus\.aws\config
```

Never share these files.

## 4.3 Verify AWS CLI configuration

Check the configured region:

```cmd
aws configure get region
```

Expected:

```text
ap-southeast-2
```

View the active configuration:

```cmd
aws configure list
```

Verify your AWS identity:

```cmd
aws sts get-caller-identity
```

Our output:

```json
{
  "UserId": "AIDA4B7G6IIR4PDNLPREP",
  "Account": "82********87",
  "Arn": "arn:aws:iam::82********87:user/fde-lab-user"
}
```

This confirms that AWS CLI is authenticated as `fde-lab-user`.

## 4.4 Verify AWS service access

Check VPCs:

```cmd
aws ec2 describe-vpcs --query "Vpcs[].VpcId"
```

Check ECR repositories:

```cmd
aws ecr describe-repositories
```

Check EKS clusters:

```cmd
aws eks list-clusters
```

These commands help verify that the CLI can communicate with the relevant AWS services.

---

# 5. Verify Your AWS Region

Our project and CLI were both configured for Sydney.

| Region                | Region code      |
| --------------------- | ---------------- |
| Asia Pacific (Sydney) | `ap-southeast-2` |
| Asia Pacific (Mumbai) | `ap-south-1`     |

Check CLI region:

```cmd
aws configure get region
```

Check the project's assigned region under:

https://settings.aws.com

Open Hold My Coffee → Additional Info.

**Important:** The CLI region must match the region where you intend to create your resources. Our project is assigned to Sydney, so we used `ap-southeast-2`.

---

# 6. Launch an EC2 Instance

EC2 (Elastic Compute Cloud) provides virtual machines in AWS.

Our objective was to launch an Ubuntu Linux machine and connect to it remotely.

## 6.1 Open EC2

1. Open AWS Console through Hold My Coffee.
2. Search for EC2.
3. Navigate to **Instances → Launch instances**.

## 6.2 Configure instance details

### Name

```text
fde-test
```

### Application and OS Images (AMI)

Select:

- Ubuntu
- Ubuntu Server LTS
- Image marked Free tier eligible

### Instance type

Select an eligible instance type:

```text
t3.micro
```

or

```text
t2.micro
```

Always verify the actual pricing and eligibility displayed in your account.

## 6.3 Create an SSH key pair

Under **Key pair (login)**:

1. Click Create new key pair.
2. Enter:

| Setting            | Value         |
| ------------------ | ------------- |
| Key pair name      | `fde-lab-key` |
| Key pair type      | RSA           |
| Private key format | `.pem`        |

3. Click Create key pair.

The private key downloads automatically.

Our downloaded file:

```text
fde-lab-key-1.pem
```

We stored it at:

```text
C:\Users\piyus\.ssh\fde-lab-key-1.pem
```

Verify the file:

```cmd
dir C:\Users\piyus\.ssh\fde-lab-key-1.pem
```

**Security:** Keep the private key safe. AWS does not allow you to download the same private key again.

## 6.4 Configure Network Settings

Under Network settings:

| Setting               | Value         |
| --------------------- | ------------- |
| Auto-assign public IP | Enable        |
| Security group        | Create new    |
| Security group name   | `fde-test-sg` |
| Allow SSH traffic     | Enabled       |
| SSH port              | 22            |
| Source                | My IP         |

### Important: Configure IPv4 correctly

We initially encountered an SSH timeout because the inbound SSH rule was configured with the wrong IP version.

For our IPv4 connection, the correct rule was:

| Field      | Value              |
| ---------- | ------------------ |
| Type       | SSH                |
| Protocol   | TCP                |
| Port range | 22                 |
| IP version | IPv4               |
| Source     | My IP (IPv4 `/32`) |

Example:

```text
49.xxx.xxx.xxx/32
```

Avoid allowing SSH from Anywhere (`0.0.0.0/0`) unless specifically required.

## 6.5 Configure storage

Example configuration:

| Setting     | Value   |
| ----------- | ------- |
| Storage     | 8 GiB   |
| Volume type | gp3 SSD |

You can retain the default storage configuration if appropriate.

## 6.6 Launch the instance

1. Click **Launch instance**.
2. Click **View all instances**.
3. Select `fde-test`.
4. Wait until the instance shows:

```text
Instance state: Running
Status checks: 2/2 checks passed
```

## 6.7 Copy Public IPv4

Select the EC2 instance.

Under the Details tab, locate:

```text
Public IPv4 address
```

Our instance address was:

```text
16.179.67.107
```

Note: Your public IP may change if the instance is stopped and restarted.

---

# 7. Connect to EC2 Using SSH

SSH (Secure Shell) allows us to connect securely to a remote Linux machine.

## 7.1 Verify SSH installation

Run:

```cmd
ssh -V
```

Our output:

```text
OpenSSH_for_Windows_9.5p2, LibreSSL 3.8.2
```

## 7.2 Connect to the EC2 instance

Run:

```cmd
ssh -i "C:\Users\piyus\.ssh\fde-lab-key-1.pem" ubuntu@16.179.67.107
```

Replace the IP address with the current Public IPv4 address of your instance.

### First-time connection

You may see:

```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type:

```text
yes
```

If successful, you should see:

```text
Welcome to Ubuntu 24.04 LTS

ubuntu@ip-172-31-xx-xx:~$
```

You are now connected to your remote Ubuntu EC2 instance.

---

# 8. Troubleshooting SSH Connection Timeout

Our initial SSH attempt returned:

```text
ssh: connect to host 16.179.67.107 port 22:
Connection timed out
```

### What caused it?

The Security Group inbound rule had an IPv6 configuration, while we were connecting to the instance using its Public IPv4 address.

### How we fixed it

1. Open EC2 → Instances.
2. Select `fde-test`.
3. Open the Security tab.
4. Click the associated Security Group.
5. Open Inbound rules.
6. Edit the SSH rule.
7. Ensure IP version is IPv4.
8. Set the source to My IP.
9. Save the rules.

### Test port 22 connectivity

From Windows Command Prompt:

```cmd
powershell -Command "Test-NetConnection 16.179.67.107 -Port 22"
```

Successful output:

```text
TcpTestSucceeded : True
```

Retry SSH:

```cmd
ssh -i "C:\Users\piyus\.ssh\fde-lab-key-1.pem" ubuntu@16.179.67.107
```

---

# 9. Useful AWS CLI Commands

| Purpose                 | Command                         |
| ----------------------- | ------------------------------- |
| Check AWS CLI version   | `aws --version`                 |
| Check configured region | `aws configure get region`      |
| View CLI configuration  | `aws configure list`            |
| Verify AWS identity     | `aws sts get-caller-identity`   |
| List VPCs               | `aws ec2 describe-vpcs`         |
| List EC2 instances      | `aws ec2 describe-instances`    |
| List ECR repositories   | `aws ecr describe-repositories` |
| List EKS clusters       | `aws eks list-clusters`         |

### Get EC2 instance details

```cmd
aws ec2 describe-instances --filters "Name=tag:Name,Values=fde-test" --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress,InstanceType]" --output table
```

This displays:

- Instance ID
- Instance state
- Public IPv4
- Instance type

---

# 10. Important AWS Security and Cost Practices

1. Never share AWS Access Key ID and Secret Access Key.
2. Never upload `.pem` files or AWS credentials to GitHub.
3. Use IAM permissions following least-privilege principles.
4. Restrict SSH access to your own IP.
5. Stop EC2 instances when not needed.
6. Remember that EBS storage and some other resources can continue incurring charges after stopping an instance.
7. Terminate unused instances and remove unnecessary resources.
8. Monitor AWS Billing and Cost Management.
9. Verify current Free Tier or promotional eligibility before launching resources.

---

# 11. Complete Deployment Checklist

## AWS Account and IAM

- [ ] AWS account/project created.
- [ ] Accessed AWS console.
- [ ] Created IAM user `fde-lab-user`.
- [ ] Generated IAM access keys.
- [ ] Downloaded credentials CSV securely.

## AWS CLI

- [ ] Installed AWS CLI.
- [ ] Configured access key and secret key.
- [ ] Configured region `ap-southeast-2`.
- [ ] Verified identity using `aws sts get-caller-identity`.
- [ ] Verified access to EC2, ECR and EKS APIs.

## EC2

- [ ] Opened EC2 console.
- [ ] Selected Ubuntu Server LTS.
- [ ] Selected eligible instance type.
- [ ] Created RSA `.pem` key pair.
- [ ] Configured Security Group.
- [ ] Configured IPv4 SSH access on port 22.
- [ ] Launched instance `fde-test`.
- [ ] Verified Running state.
- [ ] Verified 2/2 status checks.
- [ ] Copied Public IPv4 address.

## SSH

- [ ] Verified SSH installation on Windows.
- [ ] Verified private key location.
- [ ] Tested TCP port 22.
- [ ] Successfully connected to Ubuntu.

---

# 12. Next Learning Steps

After successfully connecting to EC2, the recommended progression is:

1. **Linux fundamentals:** Navigation, permissions, processes, package management.
2. **Development environment:** Install Git, Node.js and Python.
3. **Application deployment:** Deploy a Node.js + Express REST API.
4. **Docker:** Containerize and run the application.
5. **Amazon ECR:** Push and manage Docker images.
6. **Kubernetes:** Learn container orchestration and eventually deploy through EKS.

**Final outcome:** Created an IAM user, generated programmatic credentials, configured AWS CLI on Windows, launched an Ubuntu EC2 instance and successfully connected to it through SSH.

This is the complete workflow to repeat for future AWS deployments.
