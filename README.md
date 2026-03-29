# LDAP and Kerberos in Active Directory

Active Directory uses two main protocols:

## 1. LDAP (Lightweight Directory Access Protocol)

LDAP is used to:
- Query Active Directory
- Retrieve information about users and resources

### Example
- Finding a user in the directory
- Checking group membership

## 2. Kerberos

Kerberos is used for authentication in AD.

### How Kerberos Works
1. User logs in
2. Domain Controller provides a Ticket Granting Ticket (TGT)
3. User requests service access using the ticket
4. Service grants access without asking for password again

## Key Concepts
- TGT (Ticket Granting Ticket)
- TGS (Service Ticket)

## Why Important for Security
- Kerberoasting attacks target Kerberos
- Tickets can be abused (Golden/Silver Ticket attacks)

## Summary
LDAP handles directory queries, while Kerberos handles authentication.
