Welcome to the ops-error wiki! <br>
Error handling made in simple for your favorite nodejs framework.

## Installation

```bash
npm install --save express ops-error
// or
yarn add express ops-error
```

## Usage

```js
const express = require('express');
const { BadRequestError, getOpsError } = require('ops-error');
// or esm and typescript
// import { BadRequestError, getOpsError } from "ops-error";

let app = express();

// route
app.use('/user', (req, res, next) => {
    try {
        if (!req.query.name) {
            throw new BadRequestError('Bad request. query name is required');
        }
        return res.json({statusCode: 200, data: req.query.name});
    } catch (error) {
        throw error;
        // or
        // next(error);
    }
});

//handling error
app.use((err, req, res, next) => {
    // optional config
    const option = { 
        debug: true,
        request: req,
        logging: (log) => {
            // saveLogAsString(JSON.stringify(log))
        }
    };
    const data = getOpsError(err, option);
    return res.status(data.statusCode).json(data);
});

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

app.use('/user-payment', async (req, res, next) => {
    try {
        const data = await findUserPayment();
        if (!data) {
            // throw to custom error
            throw new PaymentRequiredError('User payment is required');
        }
        return res.status(200).json({
            statusCode: 200,
            data
        })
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
            "at Z:\\nodejs\\ops-error\\example\\express\\index.js:23:19"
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
https://github.com/herudi/ops-error/tree/master/example/express
<br>
<br>
Thanks for viewing this wiki. may be useful. And
if this wiki was helpful, please star and fork https://github.com/herudi/ops-error