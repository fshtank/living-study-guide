---
title: "AWS EC2 Key Pairs"
description: "Key, Value SSH keys"
categories: [Network, Security]
tags: [SSH, keys]
---

# AWS EC2 Key Pairs
 are used to securely authenticate and connect to EC2 instances. Here's what they're used for:

1. **SSH Access (Linux/Unix instances)** — When you launch an EC2 instance, you select a key pair. The public key is embedded in the instance at launch, and you use the corresponding private key (the `.pem` file you download) to SSH into the instance. This replaces password-based login, which is typically disabled by default on Amazon Linux and many other EC2 AMIs.

2. **RDP Access (Windows instances)** — For Windows EC2 instances, the key pair is used to decrypt the initial administrator password. You launch the instance with a key pair, then use that private key to retrieve the RDP password so you can log in via Remote Desktop.

3. **Identity & Access Control** — Each key pair is tied to your AWS account and acts as a cryptographic identity. You can create, import, or generate key pairs directly in the EC2 console, and manage them centrally under **Network & Security > Key Pairs**.

4. **Reusability** — A single key pair can be associated with multiple EC2 instances across regions, making it convenient to manage access consistency.

In short: key pairs provide **secure, certificate-based authentication** for connecting to your EC2 instances, replacing passwords with public-key cryptography.