## Overview

The following is a high-level list of tasks that need to be considered and implemented at some point (they are not prioritized).  The goal of this list is to help define the scope of the tasks, technologies, and patterns we need to use.

This list needs to be turned into Issues and, very quickly, this list should become obsolete.

## Tasks

### Web

- Use the [Remix Blue Stack](https://github.com/remix-run/blues-stack) as a basis for our initial setup.  It does most of what we need, and we'll swap out or remove some pieces later on
- Setup [Chakra UI with Remix](https://chakra-ui.com/getting-started/remix-guide).  See also the [Chakra UI Remix Example](https://github.com/remix-run/examples/tree/main/chakra-ui)

### Server

- Swap [Remix's Express server](https://github.com/remix-run/blues-stack/blob/main/server.ts) for [Satellite](https://www.npmjs.com/package/@senecacdot/satellite).  This may require some [tweaks to Satellite](https://github.com/Seneca-CDOT/telescope/tree/master/src/satellite) to make it usable outside of Telescope
- Use Satellite's logger (Pino)

### Auth

- Use [Samlify](https://samlify.js.org/#/) with Remix to do SAML2 auth.  See https://github.com/christopherpickering/remix-saml-authentication and https://github.com/remix-run/examples/pull/130
- Figure out solution for user vs. admin (possibly using extra security group info in SAML response from Seneca, or maybe via extra column in users database table).
- 

### DNS

- Configure AWS JS SDK v3 to use our IAM User's credentials and Region in dev/staging/production
- Configure the [Route53 client](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-route-53/) to use our Hosted Zone ID (i.e., get it from the environment)
- Create a "dns" module that we can use on the server-side (e.g., `app/lib/dns.server.ts` or something) to work with DNS records in various parts of the app.  Specifically, it will need to:
    - Use the [ChangeResourceRecordSetsCommand](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-route-53/classes/changeresourcerecordsetscommand.html) to create, update, or delete resource records in the hosted zone.
    - Write unit tests for creating, updating, and deleting resource records against a mock route53 container
    - Use the [GetChangeCommand](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-route-53/classes/getchangecommand.html) to determine when DNS records have been propagated (i.e., are ready to be used vs just requested).
    - Write unit test for querying the state of a record with AWS against a mock route53 container



### Development

- Use docker compose to create the necessary services locally and in CI/CD
- Configure MySQL container
- Configure [Moto](http://docs.getmoto.org/en/latest/) for [mock Route53](http://docs.getmoto.org/en/latest/docs/services/route53.html?highlight=route53) container.  See http://docs.getmoto.org/en/latest/docs/server_mode.html#run-using-docker
- Configure a mock SAML IdP container.  We could follow the same strategy as Telescope: use the [test-saml-idp](https://github.com/Seneca-CDOT/telescope/blob/master/docker/development.yml#L36-L49) container, [configure it](https://github.com/Seneca-CDOT/telescope/blob/master/config/saml20-idp-hosted.php), and specify [users](https://github.com/Seneca-CDOT/telescope/blob/master/config/simplesamlphp-users.php).  Or there might be a better solution?

### Testing

- Use Jest for unit testing.  See also https://sergiodxa.com/articles/test-remix-loaders-and-actions for Remix specific bits on loaders, etc.
- Use Playwright for e2e testing
- Use GitHub Actions for CI to check eslint, prettier, unit tests, e2e tests, etc.

### Deploy

- Use GitHub Actions for CD to deploy to staging server
- Use [docker swarm](https://docs.docker.com/engine/swarm/) for staging and production deployments
- Use webhooks (e.g., https://github.com/adnanh/webhook) to trigger updates on staging and production from CD

### Data

- Create an initial Prisma schema for MySQL
- Figure out how to use MySQL via docker compose in development
- Figure out the best way to encrypt private keys for secure storage in the database
