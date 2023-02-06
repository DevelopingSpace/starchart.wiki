## Proposal

Starchart is a new system being built from scratch.  As such, we have the freedom to choose our own tech stack and not worry about legacy decisions (the students next term can blame you for all of our mistakes!).

Here is a starting point for the technology we'll use to build Starchart.

1. Language: [TypeScript](https://www.typescriptlang.org/)
1. Back-End: node.js, Express, [Satellite](https://github.com/Seneca-CDOT/telescope/tree/master/src/satellite)
1. Front-End Framework: React, specifically [Remix](https://remix.run/)
1. UI Components: [Chakra UI](https://chakra-ui.com/)
1. Auth: Seneca SSO via Azure Active Directory using [SAML2](https://blog.humphd.org/not-so-simple-saml/)
1. Database: MySQL
1. ORM: [Prisma](https://www.prisma.io/)
1. Unit Testing: [Jest](https://jestjs.io/)
1. E2E Testing: [Playwright](https://playwright.dev/)
1. DNS: [Route53 (AWS Cloud)](https://aws.amazon.com/route53/)
1. Certificates: [Let's Encrypt](https://letsencrypt.org/) and [node-acme-client](https://github.com/publishlab/node-acme-client)
1. Tooling: Prettier, ESLint, Docker, docker-compose
1. CI/CD: GitHub Actions

It is assumed everyone on the team will have to learn some/all of these technologies, and knowing them beforehand is not a prerequisite.  This will be a project of learning, research, and experimentation.

[Architecture doc](https://drive.google.com/file/d/1-oxG4HhDDdjcBEKxWQoYKUbs7Gij_INa/view?usp=sharing)