# Ethical Hacking of a Cloud Platform (AWS simulated with LocalStack)

> **Warning: For educational purposes and authorized testing only.**
> Every test shown here was run in a private lab, against resources deployed for this project. Never run these techniques against systems you do not own or do not have explicit written permission to test.

## Description

Academic project (2026–2027) that audits the security of a laboratory cloud platform. The infrastructure is written with Terraform and deployed on LocalStack, a local emulator of AWS services, running on an Ubuntu virtual machine. A Kali Linux virtual machine acts as the testing workstation.

Misconfigurations were introduced on purpose, then searched for with two approaches:

1. a **classic audit**: manual checks plus Checkov, Trivy, Cloudsplaining, Prowler and ScoutSuite;
2. an **AI-assisted audit** of the same lab.

The findings were ranked with an Impact × Likelihood matrix, and fixes were made in the Terraform code.

**This repository contains the screenshots that document each step.** The Terraform source files and the raw tool reports are not included. Screenshots that show access keys, account IDs or public IP addresses were left out, so a few steps (including the Prowler and ScoutSuite results) are described here without a matching image.

## Features

What the project covers:

- Lab with 3 S3 buckets, 2 IAM users, 1 VPC, 1 subnet and 2 security groups
- Written rules of engagement: authorized tests, forbidden tests and stop conditions
- Intentional misconfigurations placed next to correctly configured resources
- Network view from Kali: TCP and UDP scans, service banners, HTTP/HTTPS and TLS checks
- S3 checks: anonymous list, read and write, encryption, versioning and logging
- IAM checks: over-privileged policy and privilege-escalation test
- Infrastructure-as-Code, IAM and cloud-posture scans
- AI-assisted analysis of the Terraform code, IAM policies and tool results
- Risk matrix, remediation in Terraform and re-checks

### Intentional misconfigurations

| ID | Misconfiguration |
|---|---|
| S3-01 | Public access block disabled on `lab-insecure-storage` |
| S3-02 | `public-read` ACL on `terraform-security-lab` |
| NET-01 | SSH (22/tcp) open to `0.0.0.0/0` in `lab-insecure-sg` |
| IAM-01 | `Action: *` on `Resource: *` for `lab-overprivileged-user` |
| VER-01 | No versioning on two buckets |
| LOG-01 | No S3 access logs and no CloudTrail |
| ENC-01 | No encryption declared in the code and no KMS key |

### Results

The audit recorded **17 findings**: 3 critical, 2 high, 10 medium and 2 low. The three critical ones are IAM-01, S3-02 and NET-03 (LocalStack API reachable from the lab network without authentication).

| Tool | Result |
|---|---|
| Checkov, vulnerable code | 51 passed, 35 failed |
| Checkov, corrected test copy | 60 passed, 26 failed |
| Trivy | 16 misconfigurations in 5 Terraform files |
| Prowler | 2472 findings: 1240 passed, 1232 failed |
| ScoutSuite | 8 IAM findings and 10 S3 findings |

Fixes shown in the screenshots: public access block enabled, ACL set to `private`, SSE (AES256) declared, versioning enabled on `lab-insecure-storage`, SSH limited to `10.0.1.0/24`, and Terraform state files ignored by Git and restricted to mode `600`. The least-privilege IAM policy is shown in the separate test copy of the code.

### Limitations

- LocalStack did not enforce S3 ACLs or IAM permissions in this lab. Anonymous access therefore worked even on `lab-secure-storage`; the evidence for S3-01 and S3-02 is the configuration itself.
- Persistence was disabled, so resources disappear when the container restarts.
- The posture tools (Prowler, ScoutSuite) are designed for real AWS accounts and work only partially here.
- These results do not prove anything about the security of a real AWS account.

## Tools

| Tool | Version | Role |
|---|---|---|
| Docker | 29.1.3 | Runs LocalStack |
| LocalStack | image `4.14.0` at installation; `2026.11.1` reported during the audit | AWS emulator |
| Terraform | 1.17.2, then 1.17.3 | Infrastructure as Code |
| Terraform AWS provider | 6.75.0 | Connects Terraform to LocalStack |
| AWS CLI | 2.42.5 (Ubuntu), 2.38.1 (Kali) | Inventory and manual checks |
| socat | 1.8.0.0 | Relay between Kali and LocalStack |
| Nmap | 7.95 | Network scans |
| Checkov | 3.4.15 | Terraform static analysis |
| Trivy | 0.77.0 | Terraform misconfiguration scan |
| Cloudsplaining | 0.9.1 | IAM policy analysis |
| Prowler | 5.55.0 | Cloud posture checks |
| ScoutSuite | 5.14.0 | Cloud posture checks |
| Claude | Opus 5.5 | AI assistant |

`curl` and `jq` were also used.

## Lab Setup

No virtual machine image is stored in this repository. Download the systems from the official sites.

| | Ubuntu VM (control host) | Kali VM (testing workstation) |
|---|---|---|
| Hypervisor | VMware | VMware |
| System | Ubuntu 24.04.4 LTS | Kali Linux (`kali-rolling`) |
| Official link | [releases.ubuntu.com/24.04](https://releases.ubuntu.com/24.04/) | [kali.org/get-kali](https://www.kali.org/get-kali/) |
| RAM | 5.9 GB | 2 GB |
| CPU | 4 | 4 |
| Disk | 50 GB | 80.1 GB |
| Network adapter 1 | NAT | NAT |
| Network adapter 2 | Host-only | Host-only |
| Lab IP | `192.168.119.139/24` (`ens33`) | `192.168.119.133/24` (`eth0`) |
| Other IP | – | `192.168.233.129/24` (`eth1`) |

These are private addresses. Replace them with your own in the commands below.

```text
Kali 192.168.119.133
   |
   |  lab network
   v
Ubuntu 192.168.119.139:4566  (socat, accepts only the Kali address)
   |
   v
LocalStack 127.0.0.1:4566  (Docker)  <-- Terraform + AWS CLI
```

## Installation

### Ubuntu

1. Install [Docker](https://docs.docker.com/engine/install/ubuntu/), [Terraform](https://developer.hashicorp.com/terraform/install), [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and [Trivy](https://trivy.dev).

2. Install the other tools:

   ```bash
   sudo apt install socat jq pipx
   pipx install checkov
   pipx install cloudsplaining
   pipx install prowler
   pipx install scoutsuite
   ```

3. Start LocalStack on the local interface only:

   ```bash
   sudo docker pull localstack/localstack:4.14.0
   sudo docker run -d --name localstack -p 127.0.0.1:4566:4566 localstack/localstack:4.14.0
   curl http://localhost:4566/_localstack/health | jq
   ```

4. Create the AWS CLI profile. LocalStack accepts dummy values: use `test` for both keys, `us-east-1` for the region and `json` for the output. Never enter real AWS credentials.

   ```bash
   aws configure --profile cloud-lab
   aws --profile cloud-lab --endpoint-url=http://127.0.0.1:4566 sts get-caller-identity
   ```

5. Open the relay for the Kali address only:

   ```bash
   sudo socat TCP4-LISTEN:4566,bind=192.168.119.139,reuseaddr,fork,range=192.168.119.133/32 TCP4:127.0.0.1:4566
   ```

### Kali

```bash
sudo apt install awscli -y
curl http://192.168.119.139:4566/_localstack/health
```

## Usage

These are the main commands used in the project. The `terraform`, `checkov` and `trivy` commands need the Terraform files, which are not in this repository; their content is partly visible in the screenshots.

**Deploy the lab (Ubuntu, in the Terraform folder)**

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

**Manual audit (Ubuntu)**

```bash
alias awsl='aws --profile cloud-lab --endpoint-url=http://127.0.0.1:4566'
awsl s3api get-bucket-encryption --bucket lab-insecure-storage
awsl s3api get-bucket-versioning --bucket lab-insecure-storage
awsl s3api get-bucket-logging --bucket lab-insecure-storage
awsl iam get-user-policy --user-name lab-overprivileged-user --policy-name lab-excessive-policy
awsl ec2 describe-security-groups
```

**View from the testing workstation (Kali)**

```bash
nmap -sV -p- --min-rate 1000 192.168.119.139
sudo nmap -sU --top-ports 20 192.168.119.139
curl -sI http://192.168.119.139:4566
aws s3 ls --no-sign-request --endpoint-url http://192.168.119.139:4566
```

**Automated tools (Ubuntu, in the project folder)**

```bash
checkov -d terraform/ --framework terraform --compact
trivy config terraform/
cloudsplaining scan-policy-file --input-file excessive-policy.json

export AWS_ENDPOINT_URL=http://127.0.0.1:4566
prowler aws --region us-east-1 --service s3 iam ec2 vpc --output-formats csv html json-ocsf --output-directory reports/prowler
scout aws --profile cloud-lab --regions us-east-1 --services s3 iam ec2 vpc --report-dir reports/scoutsuite --no-browser
```

## Project Structure

```text
.
├── README.md
├── .gitignore
└── screenshots/
    ├── 01-lab-setup/                      VMs, network, Docker, LocalStack, AWS CLI, socat
    ├── 02-terraform-deployment/           Rules of engagement, Terraform files, deployment
    ├── 03-intentional-misconfigurations/  Vulnerable configurations and their evidence
    ├── 04-manual-audit/                   Nmap, HTTP/TLS, S3, IAM and network checks
    ├── 05-automated-tools/                Checkov, Trivy, Cloudsplaining, Prowler, ScoutSuite
    ├── 06-ai-assisted-audit/              AI analysis and test of the proposed fixes
    └── 07-risk-and-remediation/           Findings table, risk matrix, fixes
```

The screenshots and their file names are in French.

## Disclaimer

**For educational purposes and authorized testing only.** The lab is vulnerable by design: keep it on an isolated network and never deploy these configurations on a real AWS account. The author is not responsible for any misuse.
