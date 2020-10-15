# Koa Error Handling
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
const { BadRequestError, getOpsError } = require('ops-error');
// or esm and typescript
// import { BadRequestError, getOpsError } from "ops-error";

const app = new Koa();
const router = new Router();

//handling error
app.use(async (ctx, next) => {
    try {
        await next();
    } catch (err) {
        // optional config
        const option = { 
            debug: true,
            request: ctx.request,
            // logging: (log) => saveLogAsString(JSON.stringify(log))
        };
        const data = getOpsError(err, option);
        ctx.status = data.statusCode;
        ctx.body = data;
    }
});

// router
router.get('/user', (ctx, next) => {
    try {
        if (!ctx.query.name) {
            throw new BadRequestError('Bad request. query name is required');
        }
        ctx.status = 200;
        ctx.body = { statusCode: 200, data: ctx.query.name };
    } catch (error) {
        throw error;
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

router.get('/user-payment', async (ctx, next) => {
    try {
        const data = await findUserPayment();
        if (!data) {
            // throw to custom error
            throw new PaymentRequiredError('User payment is required');
        }
        ctx.status = 200;
        ctx.body = { statusCode: 200, data };
    } catch (error) {
        throw error;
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

You can find in example folder. <br>
https://github.com/herudi/ops-error/tree/master/example/koa
<br>
<br>
Thanks for viewing this wiki. may be useful. And
if this wiki was helpful, please star and fork https://github.com/herudi/ops-error