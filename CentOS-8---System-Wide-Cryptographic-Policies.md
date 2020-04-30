# OS Security Deep Dive

[CentOS 8](https://www.redhat.com/en/enterprise-linux-8) is the latest major version of CentOS developed by Redhat. Along with the newest release come a variety of new features and tools. One such feature is the [System Wide Cryptographic Policies](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/security_hardening/using-the-system-wide-cryptographic-policies_security-hardening) 

## Overview

The System Wide Cryptographic Policies configure the cryptographic requirements of systems within CentOS. These systems are TLS, IPSec, SSH, DNSSec, and Kerberos. There are four options, DEFAULT, LEGACY, FUTURE, and FIPS. The main three I will be focusing on are DEFAULT, LEGACY, and FUTURE.

**DEFAULT** is obviously what the policy is typically set to, and "offers secure settings for current threat models". For example, this setting only allows RSA keys of at least 2048 bits.

**LEGACY** is less secure as it allows weaker, older algorithms and protocols to be used, such as TLS 1.0 and RSA keys of at least 1023 bit length.

**FUTURE** allows only cryptographic settings that are "believed to withstand any near-term future attacks". This does not allow SHA-1 to be used, and RSA keys must be at least 3072 bits long.

## Setup

System Wide Cryptographic Policies is included in every install of CentOS 8. The initial settings are DEFAULT



Sources: 
https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/security_hardening/using-the-system-wide-cryptographic-policies_security-hardening
https://www.youtube.com/watch?v=iApJrzdnzcs