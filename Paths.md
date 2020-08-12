# Overview

Path selectors work just like path selectors in OpenAPI with two enhancements, they can be a wildcard, i.e. `*`, or a [regular expression](#regular-expression-paths).

Path bodies have [more options than OpenAPI bodies](#additional-body-options) and "inherit" defaults from paths earlier and higher in the [route resolution](#route-resolution) process. For example, given the paths below, all `GET` requests for `/user` would be fulfilled for any server; whereas, `PUT` requests would only be successful for `https://my.companyserver.com`. All other put requests would receive `401` responses because the browser `OPTIONS` request prior to the `PUT` will get `allowOrigin: "https://my.companyserver.com"`. Or, if there is no `OPTIONS` request, ProxAPI will act as if there were one.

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

ProxAPI supports special options for limiting path use and charging for access. The charging for access is covered in the section Subscriptions. Other types of limits are discussed below.

Limits are set on the `limit` property of a path, they can be mixed and matched in a variety of ways:

```
{
  paths: {
    "/name": {
      limit: { ... }
    }
  }
}
```

## Timeout

A millisecond limit on the time allowed to respond for the server being proxied can be set.

The default is 5000 ms.

```
{
  paths: {
    "/name": {
      limit: {
         timeout: 8000
      }
    }
  }
}
```

The options `maxRetries` and `retryDelay` can also be included to retry after a timeout.

The defaults are 1 and 250 ms respectively.

```
{
  paths: {
    "/name": {
      limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500
      }
    }
  }
}
```

## Content Length

Content length is either extracted from the request header or computed if absent. Note: ProxAPI requires the content length internally to manage its workload and help prevent buffer overflow attacks. If a content length request header is not provided, the request body will be cloned and an attempt made to read it. This could slow down the apparent performance of your API. Get your clients to provide content length in their requests.

The default limit for content length is set based on your ProxAPI subscription (not the subscriptions you offer to others). See Pricing for details.

```
{
  paths: {
    "/name": {
      limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500,
         contentLength: 10000, // 1 MB
      }
    }
  }
}
```

Disable requiring content length, just set it to `false` rather than a number. This is not recommended. See the intro to this section for details.

```
{
  paths: {
    "/name": {
      limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500,
         contentLength: false
      }
    }
  }
}
```

## URI Length

The URI length includes the entire request URL including protocol, host, port, path, query string.

The default is 500 characters.

```
{
  paths: {
    "/name": {
      limit: {
         limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500,
         contentLength: 10000, // 1 MB
         uriLength: 1000, // 1000 characters
      }
    }
  }
}
```

## Frequency (Rate Limiting)

A sub-property of `limit` is `frequency`.

```
{
  paths: {
    "/name": {
      limit: {
         limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500,
         contentLength: 10000, // 1 MB
         uriLength: 1000, // 1000 characters
         frequency: { ... }
      }
    }
  }
}
```

### Max Concurrent

The property `maxConcurrent` controls the maximum number of requests to process for a given path regardless of the request origination. Note: Using the subscription feature you can also control this by subscriber.

The default is 10.

```
{
  paths: {
    "/name": {
      limit: {
         limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500,
         contentLength: 10000, // 1 MB
         uriLength: 1000, // 1000 characters
         frequency: {
           maxConcurrent: 50
         }
      }
    }
  }
}
```

The properties `minTime` and `maxTime` ...

### Priority


### Pools

You can allocated pools of time and request counts by passing a `pool` to a `frequency`:


```
{
  paths: {
    "/name": {
      limit: {
         limit: {
         timeout: 5000,
         maxRetries: 3,
         retryDelay: 500,
         contentLength: 10000, // 1 MB
         uriLength: 1000, // 1000 characters
         frequency: {
           maxConcurrent: 50,
           pool: { ... }
         }
      }
    }
  }
}
```




{frequency,timeout,requestCount=Infinity,contentLength={required:true},uriLength=1000,maxRetries=1,retryDelay=25,headers,by="ip"}

frequency {maxConcurrent=10,minTime=333,maxTime=4000,priority=1,capacity=maxConcurrent * 2,penalty = 10 * minTime,pool}







