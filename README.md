
# Getting Started with Stax (FattMerchant) API

## Introduction

API specification auto-generated from Laravel route definitions.
Base URL: https://apiprod.fattlabs.com
All routes require JWT authentication unless otherwise noted.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install apimatic-stax-sdk@0.0.1
```

For additional package details, see the [Npm page for the apimatic-stax-sdk@0.0.1 npm](https://www.npmjs.com/package/apimatic-stax-sdk/v/0.0.1).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `30000` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The credential object for bearerAuth |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, Environment, LogLevel } from 'apimatic-stax-sdk';

const client = new Client({
  bearerAuthCredentials: {
    accessToken: 'AccessToken'
  },
  timeout: 30000,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-stax-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-stax-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** Production |
| Environment2 | Development |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Team Users](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/team-users.md)
* [Team API Keys](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/team-api-keys.md)
* [Team Options](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/team-options.md)
* [Team Registration](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/team-registration.md)
* [Team Funding Accounts](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/team-funding-accounts.md)
* [Invoice Schedule](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/invoice-schedule.md)
* [Dispute File](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/dispute-file.md)
* [Payment Method](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/payment-method.md)
* [Merchant Admin](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/merchant-admin.md)
* [User Admin](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/user-admin.md)
* [Web Payment](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/web-payment.md)
* [Self](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/self.md)
* [Team](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/team.md)
* [Webhook](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/webhook.md)
* [Transaction](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/transaction.md)
* [Invoice](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/invoice.md)
* [Customer](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/customer.md)
* [Item](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/item.md)
* [File](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/file.md)
* [Integration](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/integration.md)
* [Hello Sign](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/hello-sign.md)
* [Reporting](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/reporting.md)
* [Charge](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/charge.md)
* [Credit](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/credit.md)
* [Verify](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/verify.md)
* [Terminal](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/terminal.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/sandbox.md)
* [Cache](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/controllers/cache.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/apimatic-stax-js-sdk/tree/0.0.1/doc/api-error.md)

