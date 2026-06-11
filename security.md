# Security Documentation

## Security Group Rules

### Inbound Rules

| Protocol | Port | Source | Purpose |
|----------|------|--------|---------|
| TCP | 22 | 46.25.214.175/32 | SSH admin access from my IP only |
| TCP | 80 | 0.0.0.0/0 | Public HTTP access to web server |

### Outbound Rules

| Protocol | Port | Destination | Purpose |
|----------|------|-------------|---------|
| All | All | 0.0.0.0/0 | Unrestricted outbound traffic |

## Security Decisions

### SSH restricted to my IP
Port 22 is only open to 46.25.214.175/32. This prevents anyone else on the internet from attempting to connect via SSH.

### HTTP open to anywhere
Port 80 is open to 0.0.0.0/0 because the web server is public facing and must be accessible to all users.

### ICMP blocked
Ping is not allowed because ICMP is not in the security group rules. This prevents network reconnaissance.

### Port 3306 blocked
MySQL port is not open. Tested and confirmed connection timed out.

## SSH Configuration
- Key based authentication only
- Password authentication disabled
- Public key authentication enabled
- SSH config alias configured for easy access

## Security Checklist
- ✅ SSH restricted to specific IP
- ✅ No unnecessary ports open
- ✅ Key based authentication only
- ✅ Private key permissions set to 400
- ✅ SSH config file permissions set to 600
- ⚠️ No HTTPS configured
- ⚠️ PermitRootLogin enabled (Amazon Linux default)
- ⚠️ No WAF or DDoS protection