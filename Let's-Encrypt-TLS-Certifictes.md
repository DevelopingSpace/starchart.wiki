# Let's Encrypt TLS Certificates

## Overview

Starchart uses the [Let's Encrypt](https://letsencrypt.org/) for our TLS Certificates.

This page collects various pieces of information related to Let's Encrypt, how we use it, and links to resources we need.

## Resources 

- [Let's Encrypt docs](https://letsencrypt.org/docs/)
    - [How it Works](https://letsencrypt.org/how-it-works/)
    - [Staging Environment](https://letsencrypt.org/docs/staging-environment/) for testing
    - [DNS Challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)
    - [Let's Encrypt Integration Guide](https://letsencrypt.org/docs/integration-guide/) has suggestions that apply to us
    - [Let's Encrypt Rate Limits](https://letsencrypt.org/docs/rate-limits/) need to be understood and adhered to in production
- [lets/encrypt/pebble](https://github.com/letsencrypt/pebble) is a mini version of Let's Encrypt you can [run via docker-compose](https://github.com/letsencrypt/pebble/blob/main/docker-compose.yml) on localhost and CI for testing (e.g., avoid rate limiting)
- [Client Implementations](https://letsencrypt.org/docs/client-options/)
    - [certbot](https://github.com/certbot/certbot) is the official Let's Encrypt Acme client/library written in Python
    - [Lego](https://go-acme.github.io/lego/) is the an Acme client/library written in Go. [PowerDNS pdns lego provider](https://go-acme.github.io/lego/dns/pdns/) and [source code](https://github.com/go-acme/lego/tree/master/providers/dns/pdns) for setting DNS challenge records
    - [node-acme-client](https://github.com/publishlab/node-acme-client) is probably the most up-to-date node.js client (see also [greenlock.js](https://github.com/therootcompany/greenlock.js), which doesn't seem maintained any longer)
