Welcome to the ops-error wiki! <br>
Error handling made in simple for your favorite nodejs framework.

## Installation

```bash
npm install --save koa koa-router ops-error
// or
yarn add koa koa-router ops-error
```

## Usage

```js
const Koa = require('koa');
const Router = require('koa-router');
const ops = require('ops-error');
// or esm and typescript
// import ops from 'ops-error';

ops.config({
    useDebug: false,
    // useErrorResponse is error handling
    useErrorResponse: (err, ctx) => {
        const data = ops.getError(err, ctx.request);
        ctx.status = data.statusCode;
        ctx.body = data;
    }
});

const app = new Koa();
const router = new Router();

// with wrapper (without try and catch block)
router.get('/user', ops.wrap((ctx) => {
    if (!ctx.query.name) {
        throw new ops.NotFoundError('query name not found. query name is required');
    }
    ctx.status = 200;
    ctx.body = { statusCode: 200, data: ctx.query.name };
}));

// without wrapper (with try and catch block)
router.get('/user2', (ctx) => {
    try {
        if (!ctx.query.name) {
            throw new ops.NotFoundError('query name not found. query name is required');
        }
        ctx.status = 200;
        ctx.body = { statusCode: 200, data: ctx.query.name };
    } catch (err) {
        return ops.next(err, ctx);
    }
});

app
  .use(router.routes())
  .use(router.allowedMethods());

app.listen(3000, () => {
    console.log('Success running ' + 3000);
});

```

## Usage with Koa middleware error handling
Just change useErrorResponse to false or remove useErrorResponse from config.

```js

const Koa = require('koa');
const Router = require('koa-router');
const ops = require('ops-error');

ops.config({
    useDebug: false,
    useErrorResponse: false
});

const app = new Koa();
const router = new Router();

// handling error by Koa
app.use((ctx, next) => {
    try {
        await next();
    } catch (err) {
        const data = ops.getError(err, ctx.request);
        ctx.status = data.statusCode;
        ctx.body = data;
    }
});

// with wrapper (without try and catch block)
router.get('/user', ops.wrap((ctx) => {
    if (!ctx.query.name) {
        throw new ops.NotFoundError('query name not found. query name is required');
    }
    ctx.status = 200;
    ctx.body = { statusCode: 200, data: ctx.query.name };
}));

// without wrapper (with try and catch block)
router.get('/user2', (ctx) => {
    try {
        if (!ctx.query.name) {
            throw new ops.NotFoundError('query name not found. query name is required');
        }
        ctx.status = 200;
        ctx.body = { statusCode: 200, data: ctx.query.name };
    } catch (err) {
        throw err;
    }
});

app
  .use(router.routes())
  .use(router.allowedMethods());

app.listen(3000, () => {
    console.log('Success running ' + 3000);
});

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

app.get('/user', ops.wrap(async (ctx) => {
    const data = await findUserPayment();
    if (!data) {
        throw new PaymentRequiredError('User payment is required');
    }
    ctx.status = 200;
    ctx.body = { statusCode: 200, data };
}));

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
            "at Z:\\nodejs\\ops-error\\example\\koa\\index.js:23:19"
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
    useErrorResponse: (err, ctx) => {
        const data = ops.getError(err, ctx.request);
        // after useRenameResponse is configured. response was change.
        // console.log(data)
        // {
        //     "code": 404,
        //     "error": "NotFoundError",
        //     "message": "query name not found. query name is required"
        // }
        ctx.status = data.code;
        ctx.body = data;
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
https://github.com/herudi/ops-error/tree/master/example/koa
<br>
<br>
Thanks for viewing this wiki. may be useful. And
if this wiki was helpful, please star and fork https://github.com/herudi/ops-error