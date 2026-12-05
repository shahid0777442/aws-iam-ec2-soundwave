# AWS IAM & EC2: Hosting the SoundWave Headphones Website

A step-by-step implementation of AWS Identity and Access Management (IAM), a custom VPC network, an EC2 instance, and a static e-commerce website served by Apache.

## Objectives

- Learn IAM users, groups, roles, policies and permissions
- Understand basic AWS security and the principle of least privilege
- Launch and configure an Amazon EC2 instance
- Configure a Security Group and connect to EC2
- Install a web server and deploy a basic HTML website

## Architecture

```
Internet
   |
Internet Gateway (my-internet-gateway)
   |
Route Table (my-route-table-01)  0.0.0.0/0 -> IGW
   |
VPC my-vpc-01 (10.0.0.0/24)
   |
Security Group (my-security-group)  SSH 22, HTTP 80
   |
EC2 instance (Amazon Linux + Apache)  <- IAM Role: EC2-S3-ReadRole
```

## Resources created

| Resource | Name / Value | Purpose |
|---|---|---|
| IAM Group | Developer | Shared permissions (AmazonEC2ReadOnlyAccess) |
| IAM User | dev-user1 | Console user, inherits group permissions |
| IAM Policy | EC2-StartStop-Policy | Only Describe, Start and Stop on EC2 |
| IAM Role | EC2-S3-ReadRole | Lets EC2 read S3 without access keys |
| VPC | my-vpc-01 (10.0.0.0/24) | Isolated network |
| Internet Gateway | my-internet-gateway | VPC to internet |
| Route Table | my-route-table-01 | Routes subnet traffic to the IGW |
| Security Group | my-security-group | Virtual firewall |
| EC2 | Amazon Linux, Apache | Hosts the website |

---

## Part 1: IAM

### 1. Create the user group

Group `Developer` with the managed policy `AmazonEC2ReadOnlyAccess` (start with read-only, add more only if needed).

### 2. Create the IAM user

User `dev-user1` with AWS Management Console access.

![User details](images/01-iam-user-details.png)

Custom console password, with "Users must create a new password at next sign-in" enabled.

![Password settings](images/02-iam-user-password.png)

Add the user to the `Developer` group.

![Add user to group](images/03-iam-user-add-to-group.png)

### 3. Custom least-privilege policy

[`iam/EC2-StartStop-Policy.json`](iam/EC2-StartStop-Policy.json) allows only viewing, starting and stopping EC2 instances. Anything else, such as terminating an instance, is denied by default.

![Custom policy](images/04-iam-custom-policy.png)

### 4. IAM role for EC2

Trusted entity: AWS service, EC2. Policy: `AmazonS3ReadOnlyAccess`.

![Role permissions](images/05-iam-role-permissions.png)

Role name `EC2-S3-ReadRole`.

![Role name](images/06-iam-role-name.png)

---

## Part 2: Networking (VPC)

### 1. VPC

`my-vpc-01`, IPv4 CIDR `10.0.0.0/24`, no IPv6.

![VPC](images/07-vpc.png)

### 2. Internet Gateway

Create `my-internet-gateway`, then attach it to `my-vpc-01`.

![Internet gateway](images/08-internet-gateway.png)

### 3. Route Table

Create `my-route-table-01` in `my-vpc-01`, add route `0.0.0.0/0` to the internet gateway, and associate the public subnet.

![Route table](images/09-route-table.png)

### 4. Security Group

`my-security-group` in `my-vpc-01`.

![Security group](images/10-security-group.png)

| Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | My IP (recommended) | Admin access |
| HTTP | 80 | 0.0.0.0/0 | Public website |

> Note: the screenshot shows SSH open to `0.0.0.0/0`. For anything beyond a short lab, restrict it to your own IP.

---

## Part 3: Launch EC2

1. EC2, then **Launch instance**
2. Name `my-web-server`, AMI Amazon Linux, type `t2.micro` or `t3.micro`
3. Create a new RSA key pair (`.pem`) and keep it safe
4. Network: `my-vpc-01`, public subnet, auto-assign public IP, `my-security-group`
5. Advanced details: IAM instance profile `EC2-S3-ReadRole`
6. Launch, then copy the Public IPv4 address

Connect:

```bash
chmod 400 my-key.pem
ssh -i my-key.pem ec2-user@<PUBLIC-IP>
```

---

## Part 4: Install Apache and deploy the site

```bash
sudo dnf update -y
sudo dnf install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd

sudo nano /var/www/html/index.html   # paste website/index.html
```

The site source is in [`website/index.html`](website/index.html): a single-file responsive page (HTML, CSS, vanilla JS) with a product catalogue, category filters, a cart drawer and a contact form.

---

## Result and verification

Open `http://<PUBLIC-IP>` in a browser. The browser shows "Not secure" because the site uses HTTP without an SSL certificate.

![Website home](images/11-website-home.png)

![Our Collection section](images/12-website-collection.png)

**IAM test:** sign in as `dev-user1` in a private window. Allowed actions work, and anything else (for example terminating an instance) returns **Access Denied**.

---

## Security notes

- Enable MFA on the root account and do not use it for daily work
- Restrict SSH to your own IP
- Never commit `.pem` keys or passwords (see `.gitignore`)
- Prefer IAM roles over access keys on servers
- Use HTTPS for production sites
- The public IP changes on stop/start; use an Elastic IP for a fixed address

## Troubleshooting

- **Site does not load:** check port 80 in the security group, the `0.0.0.0/0` route to the IGW, and use `http://`
- **SSH timeout:** your IP changed; update the SSH rule
- **Permission denied (publickey):** use user `ec2-user` and the correct `.pem` path
- **Apache down:** `sudo systemctl restart httpd`

## Cleanup

Terminate the EC2 instance, release any Elastic IP, delete the IGW, route table, security group and VPC, then remove the IAM user, group, policy and role.

## Repository structure

```
.
├── README.md
├── iam/EC2-StartStop-Policy.json
├── website/index.html
├── images/            # screenshots
├── .gitignore
└── LICENSE
```
