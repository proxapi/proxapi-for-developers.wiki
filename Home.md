ProxAPI is a globally distributed serverless gateway/proxy server for APIs (well it will be when we come out of beta). The core function of ProxAPI is to route requests to specific API endpoints (paths) while tracking usage, providing security, and modifying requests or responses based on emergent business needs. It has some features of RapidAPI, Serverless, Apigee, and NGINX. 

ProxAPI supports:

* Usage tracking
* Throttling
* Path Redirects
* RegExp Path Matching
* Geocode Redirects
* Client Generation (with redirects and throttling)
* Billing
* Subscription Management
* Logging to Loggly, Papertrail, Logz, Rapid7, or custom hooks

Although a WYSYWIG UI and CLI are on the roadmap, currently all configuration is done via a monolithic JSON file which subscribers store in their own GitHub repository. Checking in a new version of the file forces the ProxAPI server to retrieve and use the new configuration.

There are many sections of the configuration file that are specific to ProxAPI; however, API path specifications are a super-set of the OpenAPI specification, so experienced API designers and developers should be able to quickly master ProxAPI configurations.

The configuration file has the general surface shown below. You can navigate to the documentation sections from the surface description. We suggest looking at the [paths](./Paths) section first.

{

  headers: { ... }, // default headers to require, append, set, or remove

  accessControl: { ... }, // http CORS access control directives

  [paths](/Paths): { [...](/Paths) } // default path configurations similar to OpenAPI

  subscriptions: { ... } // subscription configurations, including path overrides

  target: { ... } // geocode targeting directives

  log: { ... }, // logging configuration

}





