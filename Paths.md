# Overview

Path selectors work just like path selectors in OpenAPI with two enhancements, they can be a wildcard, i.e. `*`, or a [regular expression](#regular-expression-paths).

Path bodies have more options than OpenAPI bodies and "inherit" defaults from paths earlier and higher in the [route resolution](#route-resolution) process. For example given the paths below, all `GET` requests for `/user` would be fulfilled for any server; whereas, `PUT` requests would only be successful for `https://my.companyserver.com`. All other put requests would receive `401` responses because the browser `OPTIONS` request prior to the `PUT` will get `allowOrigin: "https://my.companyserver.com"`. Or, if there is no `OPTIONS` request, ProxAPI will act as if there were one.

```javascript
{
  paths: {
    "*": {
      accessControl: {
	allowHeaders: "*",
	allowOrigin: "*",
	exposeHeaders: "*",
	allowMethods: "*"
      }
    },
    "/user": {
      put: {
        accessControl: {
	  allowOrigin: "https://my.companyserver.com",
        }
      }
    }
  }
}
```

In order to only place the limit on CORS browser requests, ProxAPI also supports specifying `OPTIONS` paths:

```javascript
{
  paths: {
    "*": {
      accessControl: {
	allowHeaders: "*",
	allowOrigin: "*",
	exposeHeaders: "*",
	allowMethods: "*"
      }
    },
    "/user": {
      options: {
        put: {
          accessControl: {
	    allowOrigin: "https://my.companyserver.com",
          }
        }
      }
    }
  }
}
```
# Regular Expression Paths

Since the base configuration file for ProxAPI is JavaScript not JSON regular expression paths can be inserted using square bracket notation.

```
{
  paths: {
    [/name\/.*/]: { ... }
  }
}
```

Initially the two paths below may seem ambiguous with:

```
{
  paths: {
    [/name/]: { ... } 
  }
}
{
  paths: {
    "/name/": { ... } // matches "name", if used as a regular expression
  }
}
```

However, ProxAPI processes literal matches first and a regular expression with no special characters in it is fairly pointless. Additionally, the path generated with the regular expression will not match anything, because there is no leading "/". For the paths to be identical, the regular expression would have to be `/\/name\//`.


# Route Resolution

Paths are resolved and bodies are merged according to the pseudo-code below. As a result of the resolution process the ultimate path selected will be one that could be specified directly at the OpenAPI method level, sans the additional throttling, logging, and subscription parameters that ProxAPI supports.

```
planId = request.headers[subscriberIdHeader]
(paths  
  -> * 
    -> method
  -> literal match || regular expression
     -> method)
 -> (subscriptions.plans[planId].paths
   -> * 
    -> method
  -> literal match || regular expression
     -> method)
```

# Additional Body Options

ProxAPI supports special options for rate limiting paths and charging for access. The charging for access is covered int he section Subscriptions. Rate limiting is discussed below.

## Rate Limiting

Rate limiting can be handled in a number of different ways.







