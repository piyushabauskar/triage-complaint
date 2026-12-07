sudo dnf install -y docker git python3.11 python3.11-pip
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user

# kubectl matching the cluster version (1.34)

curl -sLO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable-1.34.txt)/bin/linux/amd64/kubectl"

sudo install -m 0755 kubectl /usr/local/bin/kubectl && rm kubectl

# eksctl

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz"

tar -xzf eksctl_Linux_amd64.tar.gz -C /tmp && rm eksctl_Linux_amd64.tar.gz

sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl && rm /tmp/eksctl

exit

Now open the saved PuTTY session triage-workstation again, then:

docker run --rm hello-world | head -3
git --version; python3.11 --version; kubectl version --client; eksctl version; aws --version
