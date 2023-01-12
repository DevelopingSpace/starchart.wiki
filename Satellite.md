## Overview
[Satellite](https://www.npmjs.com/package/@senecacdot/satellite) is a Microservice Framework utilized by the [Telescope project](https://github.com/Seneca-CDOT/telescope) that helps creates an [Express](https://github.com/expressjs/express) server, with many components preconfigured. Furthermore, Satellite has built-in support for node modules such as [cors](https://www.npmjs.com/package/cors) and [Helmet](https://www.npmjs.com/package/helmet), with default settings, eliminating the need for manual installation and configuration.     

## Installation And Configuration
Satellite can be installed as a dependency in a Nodejs project using the following `npm` command:

```bash
npm install --save @senecacdot/satellite
```
To use Satellite, the following JWT verification-specific environment variables need to be configured:

| Variable | Description |
| ------------- | ------------- |
| `JWT_SECRET`  | the secret used for JWT token verification |
| `JWT_AUDIENCE`  | the audience (aud) claim expected in JWT token verification  |
| `JWT_ISSUER`  | the issuer (iss) claim expected in JWT token verification |

## Features
WIP