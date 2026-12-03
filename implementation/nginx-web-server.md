# Nginx Web Server Installation and Application Deployment

## 1. Overview

This document records the installation and configuration of Nginx on the Amazon EC2 instances deployed for the Nimbus Retail Group prototype.

Nginx was selected as the web server to demonstrate how a Linux-based EC2 instance can host and deliver a web application over HTTP.

A custom demonstration webpage was created to represent the Nimbus Retail Group website. The completed deployment was tested to confirm that the web server could serve the application.

## 2. Implementation Objectives

The Nginx deployment aimed to:

- Install a web server on Amazon Linux 2023.
- Configure and start the Nginx service.
- Create a custom demonstration webpage.
- Serve the webpage through the EC2 instance.
- Verify application accessibility.
- Demonstrate the relationship between AWS networking, compute resources, and application hosting.

## 3. Installing Nginx

After connecting to the EC2 instance through SSH, the operating system package manager was used to install Nginx.

For Amazon Linux 2023, the installation command is:

```bash
sudo dnf install nginx -y
```

The installation process retrieves the required packages and installs the Nginx web server.

## 4. Starting and Enabling the Service

After installation, the Nginx service can be started with:

```bash
sudo systemctl start nginx
```

To configure Nginx to start automatically when the operating system boots:

```bash
sudo systemctl enable nginx
```

The service status can be checked using:

```bash
sudo systemctl status nginx
```

A successful service status confirms that the Nginx service is running.

## 5. Deploying the Nimbus Retail Group Webpage

A custom HTML webpage was created for the prototype.

The default Nginx web root on a standard Amazon Linux 2023 installation is:

```text
/usr/share/nginx/html/
```

The main webpage can be created or replaced using:

```bash
sudo nano /usr/share/nginx/html/index.html
```

The HTML document was customised to represent Nimbus Retail Group and provide a simple demonstration of the organisation's web presence.

A basic example of the type of webpage that can be used is:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nimbus Retail Group</title>
</head>
<body>
    <header>
        <h1>Nimbus Retail Group</h1>
        <p>Cloud-powered retail demonstration website</p>
    </header>

    <main>
        <h2>Welcome</h2>
        <p>
            Welcome to the Nimbus Retail Group demonstration website.
            This application is hosted on Amazon EC2 using Nginx.
        </p>
    </main>
</body>
</html>
```

The example above is a representative template. The repository should contain the actual HTML used in the prototype if that source file is available.

## 6. Testing the Web Server

### 6.1 Local Service Test

The Nginx service can be tested from within the EC2 instance:

```bash
curl -I http://localhost
```

A successful HTTP response indicates that the local web server is responding.

The service can also be tested by retrieving the webpage:

```bash
curl http://localhost
```

### 6.2 External Browser Test

The deployed website was tested through a web browser using the EC2 instance's public IPv4 address.

For example, the general address format is:

```text
http://EC2_PUBLIC_IP_ADDRESS
```

The placeholder must be replaced with the instance's current public address when performing the test. Do not publish the actual address in the repository.

Successful browser access demonstrated that the web server could deliver the custom webpage through the configured AWS network.

### 6.3 Validation Checklist

- [ ] Nginx installed successfully.
- [ ] Nginx service started.
- [ ] Nginx service enabled at boot, if configured.
- [ ] Custom webpage created.
- [ ] Webpage stored in the Nginx document root.
- [ ] Local HTTP response verified.
- [ ] External browser access verified.
- [ ] Both deployed web servers tested, if applicable.

## 7. Troubleshooting

### Issue: Website Not Accessible

When a web server is not accessible externally, several configuration layers should be checked.

**Application layer:** Confirm that Nginx is installed and running.

```bash
sudo systemctl status nginx
```

**Operating system layer:** Confirm that the expected web server process is active and that the correct document root contains the webpage.

**AWS network layer:** Review the EC2 security group and confirm that inbound HTTP traffic is permitted from the intended source.

**Subnet and routing layer:** Confirm that the instance has the required public addressing and that the subnet route table directs internet-bound traffic to the Internet Gateway.

This layered troubleshooting approach helps distinguish web server configuration problems from AWS networking problems.

## 8. Security Considerations

The prototype used HTTP to demonstrate basic web hosting.

HTTP does not encrypt application traffic. A production deployment should use HTTPS with a valid TLS certificate.

The proposed production architecture should terminate HTTPS at the Application Load Balancer or another appropriately configured entry point. Application instances should accept traffic only from the intended load balancer security group.

Additional production controls should include:

- Regular operating system and Nginx updates.
- Restricted administrative access.
- Appropriate security group rules.
- Secure application configuration.
- Centralised logging and monitoring.
- Protection against accidental exposure of sensitive files.

## 9. Outcome

The Nginx deployment demonstrated the successful use of Amazon EC2 as a web hosting platform.

The two Linux-based instances were prepared with Nginx, and the custom Nimbus Retail Group demonstration webpage was created and served successfully.

This implementation validated the foundational application-hosting capability of the prototype and provided practical experience with Linux package management, service administration, web server configuration, and application testing.

## 10. Future Improvements

The prototype can be extended through the following improvements:

1. Configure HTTPS using AWS Certificate Manager and an Application Load Balancer.
2. Place application instances in private subnets.
3. Introduce an Auto Scaling Group to manage application capacity.
4. Deploy application instances across multiple Availability Zones.
5. Centralise application logs and metrics through CloudWatch.
6. Introduce a controlled application deployment process.
7. Implement automated configuration management and infrastructure as code.
