Welcome to the ops-error wiki! <br>
Error handling made in simple for your favorite nodejs framework.

## Installation

```bash
npm install --save @hapi/hapi ops-error
// or
yarn add @hapi/hapi ops-error
```

## Usage

```js
const Hapi = require('@hapi/hapi');
const { BadRequestError, getOpsError } = require('ops-error');
// or esm and typescript
// import { BadRequestError, getOpsError } from "ops-error";

const init = async () => {
    const PORT = 3000;
    const app = Hapi.server({
        port: PORT,
        host: 'localhost'
    });

    // router
    app.route({
        method: 'GET',
        path: '/user',
        handler: (request, h) => {
            try {
                if (!request.query.name) {
                    throw new BadRequestError('Bad request. query name is required');
                }
                return h.response({statusCode: 200, data: request.query.name});
            } catch (error) {
                throw error;
            }
        }
    });

    // handling error
    app.ext('onPreResponse', (request, h) => {
        if (request.response instanceof Error) {
            // optional config
            const option = { 
                debug: true,
                request: request,
                // logging: (log) => saveLogAsString(JSON.stringify(log))
            };
            const error = request.response;
            const data = getOpsError(error, option);
            return h.response(data).code(data.statusCode);
        }
        return h.continue;
    });

    await app.start();
    console.log('Success running ' + PORT);
};

process.on('unhandledRejection', (err) => {
    console.log(err);
    process.exit(1);
});

init();

```

## Custom throw error
```js

// PaymentRequiredError.js

const { OpsError } = require("ops-error");

class PaymentRequiredError extends OpsError {
    getCode() { return 402 };
    getName() { return 'PaymentRequiredError' };
}

module.exports = PaymentRequiredError;

```

```js

// route

...

const PaymentRequiredError = require("./PaymentRequiredError");

app.route({
    method: 'GET',
    path: '/user-payment',
    handler: (request, h) => {
        try {
            const data = await findUserPayment();
            if (!data) {
                // throw to custom error
                throw new PaymentRequiredError('User payment is required');
            }
            return h.response({statusCode: 200, data});
        } catch (error) {
            throw error;
        }
    }
});

...

```

## Response Error
Now, you can see response error in json or you can use template engine like ejs and other.
```js
// example response error :
{
    "statusCode": 404,
    "name": "NotFoundError",
    "message": "User Not Found"
}

// example response error if debug = true :
{
    "statusCode": 404,
    "name": "NotFoundError",
    "message": "User Not Found",
    "debug": {
        "stack": [
            "at Z:\\nodejs\\ops-error\\example\\hapi\\index.js:23:19"
        ],
        "request": {
            "method": "GET",
            "uri": "/user",
            "headers": {
                "user-agent": "PostmanRuntime/7.26.5",
                "accept": "*/*",
                "postman-token": "7e6ee0e1-c692-40db-b71b-7284c80e22bb",
                "host": "localhost:3000",
                "accept-encoding": "gzip, deflate, br",
                "connection": "keep-alive"
            }
        },
        "httpCode": 404
    }
}
```

You can find in example folder. <br>
https://github.com/herudi/ops-error/tree/master/example/hapi
<br>
<br>
Thanks for viewing this wiki. may be useful. And
if this wiki was helpful, please star and fork https://github.com/herudi/ops-error