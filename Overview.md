ProxAPI is a globally distributed gateway/proxy server for APIs. It has some features of RapidAPI, Serverless, Apigee, and NGINX. It supports:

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


