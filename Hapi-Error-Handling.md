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
const ops = require('ops-error');
// or esm and typescript
// import ops from 'ops-error';

ops.config({
    useDebug: false,
    // useErrorResponse is error handling
    useErrorResponse: (error, request, h) => {
        const data = ops.getError(error, request);
        return h.response(data).code(data.statusCode);
    }
});

const init = async () => {
    const PORT = 3000;
    const app = Hapi.server({
        port: PORT,
        host: 'localhost'
    });

    // with wrapper (without try and catch block)
    app.route({
        method: 'GET',
        path: '/user',
        handler: ops.wrap((request, h) => {
            if (!request.query.name) {
                throw new ops.NotFoundError('query name not found. query name is required');
            }
            return h.response({statusCode: 200, data: request.query.name});
        })
    });

    // without wrapper (with try and catch block)
    app.route({
        method: 'GET',
        path: '/user2',
        handler: (request, h) => {
            try {
                if (!request.query.name) {
                    throw new ops.NotFoundError('query name not found. query name is required');
                }
                return h.response({statusCode: 200, data: request.query.name});
            } catch(error) {
                return ops.next(error, request, h);
            }
        }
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

## Usage with native hapi error handling

Just change useErrorResponse to false or remove useErrorResponse from config.

```js
const Hapi = require('@hapi/hapi');
const ops = require('ops-error');
// or esm and typescript
// import ops from 'ops-error';

ops.config({
    useDebug: false,
    useErrorResponse: false
});

const init = async () => {
    const PORT = 3000;
    const app = Hapi.server({
        port: PORT,
        host: 'localhost'
    });

    // with wrapper (without try and catch block)
    app.route({
        method: 'GET',
        path: '/user',
        handler: ops.wrap((request, h) => {
            if (!request.query.name) {
                throw new ops.NotFoundError('query name not found. query name is required');
            }
            return h.response({statusCode: 200, data: request.query.name});
        })
    });

    // without wrapper (with try and catch block)
    app.route({
        method: 'GET',
        path: '/user2',
        handler: (request, h) => {
            try {
                if (!request.query.name) {
                    throw new ops.NotFoundError('query name not found. query name is required');
                }
                return h.response({statusCode: 200, data: request.query.name});
            } catch(error) {
                throw error;
            }
        }
    });

    // handling error
    app.ext('onPreResponse', (request, h) => {
        if (request.response instanceof Error) {
            const error = request.response;
            const data = ops.getError(error, request);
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

const { OpsError } = require('ops-error');

class PaymentRequiredError extends OpsError {
    getCode() { return 402; }
    getName() { return 'PaymentRequiredError'; }
}

module.exports = PaymentRequiredError;
```

```js

// route

...

const PaymentRequiredError = require("./PaymentRequiredError");

app.route({
    method: 'GET',
    path: '/user',
    handler: ops.wrap(async (request, h) => {
        const data = await findUserPayment();
        if (!data) {
            throw new PaymentRequiredError('User payment is required');
        }
        return h.response({ statusCode: 200, data });
    })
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
    "message": "query name not found. query name is required"
}

// example response error if debug = true :
{
    "statusCode": 404,
    "name": "NotFoundError",
    "message": "query name not found. query name is required",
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

## Example Config

```js

...

const ops = require('ops-error');

ops.config({
    // debugging
    useDebug: true,
    // logging = Boolean or (log) => void
    useLogging: (log) => {
        // ops.print(log);
        // saveLogErrorAsString(JSON.stringify(log));
    },
    // rename response key. the default is { statusCode, name, message }.
    useRenameResponse: {
        // rename statusCode to code
        statusCode: 'code',
        // rename name to error
        name: 'error'
    },
    useErrorResponse: (error, request, h) => {
        const data = ops.getError(error, request);
        // after useRenameResponse is configured. response was change.
        // console.log(data)
        // {
        //     "code": 404,
        //     "error": "NotFoundError",
        //     "message": "query name not found. query name is required"
        // }
        return h.response(data).code(data.code);
    }
});

...

```
## List Error Available In This Library

|Class |Code |
|--- |--- |
|`BadRequestError`|400|
|`UnauthorizedError`|401|
|`ForbiddenError`|403|
|`NotFoundError`|404|
|`MethodNotAllowedError`|405|
|`RequestTimeoutError`|408|
|`ConflictError`|409|
|`UnsupportedMediaTypeError`|415|
|`UnprocessableEntityError`|422|
|`InternalServerError`|500|
|`NotImplementedError`|501|
|`BadGatewayError`|502|
|`ServiceUnavailableError`|503|

## Method

|Name |Description |
|--- |--- |
|`ops.config`|Configure ops error. Example =>  `ops.config({ yourconfig })`|
|`ops.getError`|Display error status, name and message. Example =>  `const data = ops.getError(err, req?);`|
|`ops.print`|print in terminal. Example => `ops.print(data)`|
|`ops.wrap`|Wrap an asynchronous without try and catch. Example => `ops.wrap((req, res) => res;)`|
|`ops.next`|Optional if an function using try and catch block. Example => `ops.next(err, req, res)`|

You can find in example folder. <br>
https://github.com/herudi/ops-error/tree/master/example/hapi
<br>
<br>
Thanks for viewing this wiki. may be useful. And
if this wiki was helpful, please star and fork https://github.com/herudi/ops-error
```
