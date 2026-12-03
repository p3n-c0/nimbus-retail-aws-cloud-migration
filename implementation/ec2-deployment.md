# Amazon EC2 Deployment and Administration

## 1. Overview

This document records the deployment and administration of the Amazon EC2 instances used in the Nimbus Retail Group AWS prototype.

Two EC2 instances were deployed using Amazon Linux 2023 and the `t3.micro` instance type. They provided the compute environment for hosting the demonstration website through Nginx.

The deployment covered instance provisioning, network selection, key-pair configuration, SSH access, operating system administration, and basic connectivity troubleshooting.

## 2. Deployment Objectives

The EC2 implementation aimed to:

- Provision Linux-based cloud computing resources.
- Deploy instances within the Nimbus Retail Group VPC.
- Establish secure remote administrative access.
- Prepare the operating system for web server installation.
- Provide the compute foundation for the demonstration application.

## 3. Instance Configuration

The prototype used the following configuration:

| Setting | Configuration |
|---|---|
| Service | Amazon EC2 |
| Operating system | Amazon Linux 2023 |
| Instance type | `t3.micro` |
| Number of instances | 2 |
| Network | Nimbus-VPC |
| Subnet | Configured public subnet |
| Administrative access | SSH |
| Authentication | EC2 key pair |

Record the exact Availability Zones, security group identifiers, storage configuration, and instance identifiers from the AWS console if they are needed in the final evidence. Do not publish sensitive identifiers or connection details.

## 4. Instance Provisioning

### 4.1 Selecting the Amazon Machine Image

Amazon Linux 2023 was selected as the operating system for the EC2 instances.

The operating system provided a Linux environment suitable for installing and operating Nginx.

### 4.2 Selecting the Instance Type

The `t3.micro` instance type was selected for the prototype.

This instance type provided a small compute environment appropriate for demonstrating basic web hosting. It should not be treated as a production sizing recommendation without workload testing.

### 4.3 Configuring Network Settings

During instance creation, the Nimbus Retail Group VPC and intended public subnet were selected.

The instance networking configuration was reviewed to ensure that the instance had the connectivity required for the prototype.

### 4.4 Configuring the Key Pair

An EC2 key pair was used to support SSH authentication.

The private key was downloaded and retained locally for administrative access.

The private key must never be committed to the GitHub repository. Only the non-sensitive fact that key-based SSH authentication was used should be documented publicly.

### 4.5 Configuring the Security Group

The instance security group was used to control network access.

For the prototype, the rules needed to support the intended administrative and web traffic. The final documented configuration should be taken from the actual security group rather than assumed.

A suitable reference configuration for a public web-server prototype is:

| Protocol | Port | Intended source | Purpose |
|---|---:|---|---|
| TCP | 22 | Trusted administrator IP or approved access path | SSH administration |
| TCP | 80 | Intended web clients | HTTP web access |
| TCP | 443 | Only if HTTPS is configured | HTTPS web access |

The table above describes the intended access model. It is not confirmation that every rule was configured in the deployed security group.

SSH should not be open to all IPv4 addresses in a production environment.

## 5. Connecting to EC2 from Windows

The deployed instances were administered remotely from a Windows workstation using SSH through Command Prompt.

The general connection syntax is:

```bash
ssh -i "PATH_TO_PRIVATE_KEY.pem" ec2-user@PUBLIC_IP_ADDRESS
```

Replace the placeholders with the local key path and the instance's current public IPv4 address. Do not place actual public IP addresses or private key files in this repository.

For Amazon Linux, the default administrative username is commonly `ec2-user`.

### 5.1 Private-Key Permission Issue

An SSH connection attempt initially encountered a private-key permission problem on Windows.

The issue related to the permissions applied to the downloaded private key file.

The key file's access permissions were reviewed and restricted so that the SSH client could use it securely.

**Lesson learned:** Private-key file permissions are an important part of SSH authentication. Windows file permissions may need to be adjusted before an OpenSSH connection can succeed.

## 6. Instance Administration

After connecting to the Linux instances, administrative commands were used to inspect and prepare the operating system.

Useful commands for documenting and verifying the environment include:

```bash
# Display operating system information
cat /etc/os-release

# Display kernel information
uname -r

# Display available memory
free -h

# Display filesystem usage
df -h

# Display CPU information
lscpu

# Display active network interfaces
ip addr
```

These commands provide information that can help verify the operating system and assess the resources available to the web server.

## 7. Troubleshooting and Recovery

### Issue 1: SSH Connectivity Timeout

**Observed behaviour:** SSH connections to an EC2 instance timed out during troubleshooting.

**Investigation:** The instance's operational state and network connectivity were reviewed.

**Additional context:** Background CPU-load commands had been started repeatedly during earlier testing. This could consume available compute resources and affect responsiveness.

**Recovery:** The instance was rebooted during troubleshooting, and SSH connectivity was subsequently restored.

**Lesson learned:** Resource-intensive testing should be controlled carefully on small instance types. Before running load tests, establish a monitoring baseline and understand the potential effect on system responsiveness.

### Issue 2: Changing Public IPv4 Address

An EC2 instance using an automatically assigned public IPv4 address may receive a different address after certain stop/start operations.

Administrative connection records and local SSH commands should therefore use the current instance address rather than assuming an earlier address remains valid.

For production systems requiring stable public endpoints, an appropriate networking design should be used instead of relying on an instance's automatically assigned public IPv4 address.

## 8. Validation

The deployment was considered successful when:

- Both EC2 instances were launched successfully.
- The instances used the intended Amazon Linux operating system.
- SSH administration was established.
- The operating system was accessible for configuration.
- Nginx could subsequently be installed and operated on the instances.
- The hosted demonstration webpage could be served successfully.

Supporting evidence should include redacted screenshots of the EC2 instance list, instance configuration, and successful SSH administration where appropriate.

## 9. Security Considerations

The prototype used SSH key-based authentication for administrative access.

For a production deployment, additional controls should include:

- Restricting SSH access to approved sources or replacing direct SSH with Systems Manager Session Manager.
- Avoiding long-term storage of credentials on application instances.
- Using IAM roles for AWS service access.
- Applying operating system security updates.
- Restricting security group rules to required traffic.
- Monitoring relevant instance activity.
- Maintaining appropriate backup and recovery procedures.

## 10. Outcome

The EC2 deployment established two Linux-based compute instances for the Nimbus Retail Group prototype.

The implementation demonstrated instance provisioning, network configuration, key-based SSH administration, Linux server management, and recovery from connectivity problems.

These activities provided the compute foundation for the Nginx web server deployment documented separately.
