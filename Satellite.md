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

## Example Usage
- [Basic Usage](#Basic-Usage)
- [Contructor Options](#Constructor-Options)
- [Middleware](#Middleware)
- [Logger](#Logger)
- [Hash](#Hash)
- [Create Service Token](#Create-Service-Token)
- [Create Error](#Create-Error)
- [fetch](#fetch)

### Basic Usage
```javascript
// index.js

// import the Satellite constructor and preconfigured logger
const { Satellite, logger } = require('@senecacdot/satellite');

// defining the microservice
const service = new Satellite();

const HTTP_PORT = process.env.PORT || 8000;

// adding a route
service.router.get('/home', (req, res) => {
    res.json({ message: 'Hello from Home route'});
});

// run service on specified port:
service.start(HTTP_PORT, () => {
    logger.info(`Satellite microservice running on port: ${HTTP_PORT}`);
});
```

### Constructor Options
### Middleware
### Logger
### Hash
### Create Service Token
### Create Error
### fetch