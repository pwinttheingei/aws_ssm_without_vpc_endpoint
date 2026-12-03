# Connect to Private EC2 Instances via AWS SSM (Without VPC Endpoints)

This guide covers installing the AWS Systems Manager (SSM) Session Manager plugin, reviewing sample Terraform outputs, and connecting to private EC2 instances using SSM without dedicated VPC endpoints (relying on outbound internet access such as a NAT Gateway and an IAM instance profile with `AmazonSSMManagedInstanceCore`).

## Prerequisites

- AWS CLI configured with valid credentials and permissions to start SSM sessions
- Private EC2 instances with the SSM Agent running, an IAM role attached (`AmazonSSMManagedInstanceCore`), and outbound HTTPS (`443`) connectivity to AWS SSM endpoints


## 1. Install the Session Manager Plugin (Ubuntu / Debian 64-bit)

Reference: [Install the Session Manager plugin on Debian Server and Ubuntu](https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-debian-and-ubuntu.html)


<!-- ## 1. Install the Session Manager Plugin (macOS Apple Silicon Example)

Reference documentation: [Install the Session Manager plugin on macOS](https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html)

```bash
curl "[https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg](https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg)" -o "session-manager-plugin.pkg"
sudo installer -pkg session-manager-plugin.pkg -target /
sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
rm -rf session-manager-plugin.pkg -->
