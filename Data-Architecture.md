## Overview

Starchart needs to store different pieces of information related to users, their subdomains, and TLS/SSL certificates.

## Technologies

Data is stored in MySQL (production) or SQLite (development/testing).  We use both the [Prisma ORM](https://www.prisma.io/) to work directly with data, and [PowerDNS](PowerDNS), which uses MySQL and SQLite via [backends](https://doc.powerdns.com/authoritative/backends/index.html).

## Data Requirements

The exact data and schemas used in Starchart are still be designed.  However, we provide an initial set of requirements for the data.

The system needs to manage and store a number of different types of data, including:

1. Users
2. Subdomains
3. Certificates

### Users

Users are authenticated using [Seneca's Azure Active Directory via SAML2](https://blog.humphd.org/not-so-simple-saml/). Once authenticated, the following information is known about a user (all specifics have been changed or revoked below):

```json
{
  "issuer": "https://sts.windows.net/...idp-uuid.../",
  "inResponseTo": "_851...",
  "sessionIndex": "_dfa...",
  "nameID": "username@seneca-domain.ca",
  "nameIDFormat": "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress",
  "http://schemas.microsoft.com/identity/claims/tenantid": "...app-uuid...",
  "http://schemas.microsoft.com/identity/claims/objectidentifier": "...uuid...",
  "http://schemas.microsoft.com/identity/claims/displayname": "Full Name",
  "http://schemas.microsoft.com/identity/claims/identityprovider": "https://sts.windows.net/...app-uuid.../",
  "http://schemas.microsoft.com/claims/authnmethodsreferences": "http://schemas.microsoft.com/ws/2008/06/identity/authenticationmethod/password",
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname": "Firstname",
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname": "Lastname",
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress": "username@seneca-domain.ca",
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name": "username@seneca-domain.ca",
  "sAMAccountName": "username"
} 
```

When a user logs into the system for the first time, a new `User` record is created, and the following record is created using this information:

|Column Name|Initial Value| Note |
|-----------|-------------|------|
|username   | "username" | Unique, Primary Key, the username portion of http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress |
|email      | "username@address.com" | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress|
|name       | "Full Name" | http://schemas.microsoft.com/identity/claims/displayname|
|createdAt  | Current Date and Time||
|expiresAt  | 1 Year from Today | Unless renewed, expire in 1 year (i.e., delete all subdomains, revoke certificate, delete User) |
|disabled   | false | Accounts are enabled by default, but can be disabled (subdomains disabled, account locked) |

### Subdomains

A `User` can have **many** `Subdomain`s.  The `User`'s `Subdomain`s are stored in two places.  First, in a `Subdomain` table:

|Column Name|Value        | Note |
|-----------|-------------|------|
|username   | "username" | Foreign Key to User table |
|subdomain  | "ccp555.username.example.com." | Canonical name of subdomain in PowerDNS (note trailing `.`)|  
|description| "CCP555 AWS Load Balancer" | Free-form information about how this domain is being used |
|createdAt  | Current Date and Time||

The second place that subdomains are stored is in the [PowerDNS](PowerDNS) authoritative DNS server using the [HTTP API](https://doc.powerdns.com/authoritative/http-api/index.html#working-with-the-api).  PowerDNS also stores its information in the database, but is managed separately (i.e., not by us).  PowerDNS stores subdomains as [`RRSet` objects](https://doc.powerdns.com/authoritative/http-api/zone.html#rrset) within a [`Zone`](https://doc.powerdns.com/authoritative/http-api/zone.html#zone) (e.g., `example.com`).

Each [`RRSet` object](https://doc.powerdns.com/authoritative/http-api/zone.html#rrset) includes the following information:

|Name       |Value        | Note |
|-----------|-------------|------|
|name       | "ccp555.username.example.com." | Canonical name of subdomain, matches Subdomain table |
|type       | "CNAME"     | DNS Record type, one of "A", "AAAA", or "CNAME" |  
|ttl        | 3600 | DNS TTL in seconds |
|record.content | "some.external.domain" | Value of the DNS record (e.g., ip address, domain name) |
|record.disabled| false | Whether or not this subdomain is disabled (maps to `disabled` in `User` table |

PowerDNS allows an RRSet to include one or more [comments](https://doc.powerdns.com/authoritative/http-api/zone.html#comment), but we use our own tables (`User`, `Subdomain`) to keep track of this information.

### Certificates
