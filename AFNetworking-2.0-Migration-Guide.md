
AFNetworking 2.0 Migration Guide
================================

[AFNetworking 2.0](https://github.com/AFNetworking/AFNetworking/tree/2.0) is the fortcoming major release of [AFNetworking](http://afnetworking.com), a delightful networking library for iOS & Mac OS X. As a major release, following [Semantic Versioning](http://semver.org) conventions, 2.0 introduces several API-breaking changes with its new architecture, which adds support for `NSURLSession` and introduces a new serialization-based approach to content negotiation.

This guide is provided in order to ease the transition of existing applications using AFNetworking 1.X to the latest APIs, as well as explain the design and structure of new and changed functionality.

## New Requirements: iOS 7, Mac OS X 10.9, & Xcode 5

AFNetworking 2.0 officially supports iOS 7, Mac OS X 10.9 Mavericks, and Xcode 5. If you'd like to use AFNetworking in a project targeting a base SDK of iOS 5 or 6, or Mac OS X 10.7 or 10.8, use the latest tagged 1.x release. For iOS 4.3 and Mac OS X 10.6 support, use the latest tagged 0.10.x release.

## Serialization

One of the most significant changes in AFNetworking 2.0 is its new architecture for content negotiation and serialization. Previously, response validation and serialization was delegated to `AFHTTPRequestOperation` and its subclasses, with content-specific logic scattered throughout implementations for `setCompletionBlockWithSuccess:failure:` and other properties. In 2.0, all of this logic is encapsulated in a serializer object that conforms to `<NSURLResponseSerialization>`.

The concept of serialization is also extended to requests, as a way to decouple request factory functionality from `AFHTTPClient`, such as default headers, authentication, and URL query string parameter serialization. Now, these features are encapsulated in a serializer object that conforms to `<NSURLRequestSerialization>`.

Both `<NSURLRequestSerialization>` & `<NSURLResponseSerialization>` are lightweight protocols, with a single method each:

### <AFURLRequestSerialization>

```objective-c
- (NSURLRequest *)requestBySerializingRequest:(NSURLRequest *)request
                               withParameters:(NSDictionary *)parameters
                                        error:(NSError *__autoreleasing *)error
```

### <AFURLResponseSerialization>

```objective-c
- (id)responseObjectForResponse:(NSURLResponse *)response
                           data:(NSData *)data
                          error:(NSError *__autoreleasing *)error
```

AFNetworking 2.0 comes with a base set of serializations for content types like JSON, XML, property lists, and images. Each of these serializers inherit from a common superclass, `AFHTTPSerializer`, which serves as a concrete implementation of both `<AFURLRequestSerialization>` & `<AFURLResponseSerialization>`, providing a default URL query string parameter serialization scheme and default headers for requests, and MIME type and status code validation for responses.

For requests with methods not included in `HTTPMethodsEncodingParametersInURI`, `AFJSONSerializer` will encode parameters as JSON in the HTTP body, setting the `Content-Type` header accordingly. Likewise, `AFPropertyListSerializer` will encode parameters and set the request header for `plist` content.

In 2.0, `AFHTTPClient` adds `requestSerializer` and `responseSerializer` properties. `AFHTTPRequestOperation` adds a `responseSerializer` property as well, which makes it the preferred request operation class for requests of any content type, rather than being merely a superclass.

`requestSerializer` is responsible for adding authentication and other shared headers to requests created with `-requestWithMethod:URLString:parameters:`.

`responseSerializer` is responsible for serializing a response and its associated data into a response object, or generating an error if the response is invalid. Serialization occurs in the completion block of request operations and session tasks.

Response serializers can also be chained, using `AFCompoundSerializer`. Compound serializers consult each component serializer in order, until it finds one that successfully performs `responseObjectForResponse:data:error:` without generating an error. If a request operation or task, for example, wanted to be able to handle both JSON and XML responses using a single code path, this can be accomplished by setting a compound serializer with XML and JSON serializer components as the `responseSerializer` of the HTTP request operation or HTTP client.

## NSURLSession & AFURLSessionManager

New in iOS 7 & Mac OS X 10.9 Mavericks, `NSURLSession` replaces `NSURLConnection` as the preferred class for network transfers in the Foundation framework.

Unlike `NSURLConnection` objects, which each share application-wide settings for session management, cache policies, cookie storage, and URL protocols, `NSURLSession` objects can configure these all individually. Once a session is initialized with a particular configuration, it can dispatch tasks to fetch data, and upload or download files.

AFNetworking 2.0 introduces `AFURLSessionManager`, which manages an `NSURLSession` object based on a specified `NSURLSessionConfiguration` object, and conforms to `<NSURLSessionTaskDelegate>`, `<NSURLSessionDataDelegate>`, `<NSURLSessionDownloadDelegate>`, and `<NSURLSessionDelegate>`. Convenience methods to inspect and cancel tasks are provided, as well as block-based callback properties for each delegate method (14 across 4 different protocols).

## AFHTTPClient

As of 2.0, `AFHTTPClient` now inherits from `AFURLSessionManager` (previously `NSObject`), adding support for session tasks to its existing request operations functionality. The HTTP verb convenience methods `getPath:parameters:success:failure:` have been renamed to `GET:parameters:success:failure:`, and now initialize, run, and return session data tasks:

<table>
  <thead>
    <tr>
      <th>AFNetworking 1</th>
      <th>AFNetworking 2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>
<pre>- (void)getPath:(NSString *)URLString
     parameters:(NSDictionary *)parameters
        success:(void (^)(AFHTTPRequestOperation *, id ))success
        failure:(void (^)(AFHTTPRequestOperation *, NSError *))failure</pre></code></td>
      <td><code>
<pre>- (NSURLSessionDataTask *)GET:(NSString *)URLString
                   parameters:(NSDictionary *)parameters
                      success:(void (^)(NSHTTPURLResponse *, id))success
                      failure:(void (^)(NSError *))failure</pre></code></td>
    </tr>
    <tr>
      <td><code>
<pre>- (void)headPath:(NSString *)URLString
      parameters:(NSDictionary *)parameters
         success:(void (^)(AFHTTPRequestOperation *, id ))success
         failure:(void (^)(AFHTTPRequestOperation *, NSError *))failure</pre></code></td>
      <td><code>
<pre>- (NSURLSessionDataTask *)HEAD:(NSString *)URLString
                    parameters:(NSDictionary *)parameters
                       success:(void (^)(NSHTTPURLResponse *))success
                       failure:(void (^)(NSError *))failure</pre></code></td>
    </tr>
    <tr>
      <td><code>
<pre>- (void)postPath:(NSString *)URLString
      parameters:(NSDictionary *)parameters
         success:(void (^)(AFHTTPRequestOperation *, id ))success
         failure:(void (^)(AFHTTPRequestOperation *, NSError *))failure</pre></code></td>
      <td>
        <code>
<pre>- (NSURLSessionDataTask *)POST:(NSString *)URLString
                    parameters:(NSDictionary *)parameters
                       success:(void (^)(NSHTTPURLResponse *, id))success
                       failure:(void (^)(NSError *))failure</pre>
        </code>
        <code>
<pre>- (NSURLSessionDataTask *)POST:(NSString *)URLString
                    parameters:(NSDictionary *)parameters
     constructingBodyWithBlock:(void (^)(id <AFMultipartFormData>))block
                       success:(void (^)(NSHTTPURLResponse *, id))success
                       failure:(void (^)(NSError *))failure</pre>
        </code>
      </td>
    </tr>
    <tr>
      <td><code>
<pre>- (void)putPath:(NSString *)URLString
     parameters:(NSDictionary *)parameters
        success:(void (^)(AFHTTPRequestOperation *, id ))success
        failure:(void (^)(AFHTTPRequestOperation *, NSError *))failure</pre></code></td>
      <td><code>
<pre>- (NSURLSessionDataTask *)PUT:(NSString *)URLString
                   parameters:(NSDictionary *)parameters
                      success:(void (^)(NSHTTPURLResponse *))success
                      failure:(void (^)(NSError *))failure</pre></code></td>
    </tr>
      <tr>
      <td><code>
<pre>- (void)patchPath:(NSString *)URLString
       parameters:(NSDictionary *)parameters
          success:(void (^)(AFHTTPRequestOperation *, id ))success
          failure:(void (^)(AFHTTPRequestOperation *, NSError *))failure</pre></code></td>
      <td><code>
<pre>- (NSURLSessionDataTask *)PATCH:(NSString *)URLString
                     parameters:(NSDictionary *)parameters
                        success:(void (^)(NSHTTPURLResponse *))success
                        failure:(void (^)(NSError *))failure</pre></code></td>
    </tr>
    <tr>
      <td><code>
<pre>- (void)deletePath:(NSString *)URLString
        parameters:(NSDictionary *)parameters
           success:(void (^)(AFHTTPRequestOperation *, id ))success
           failure:(void (^)(AFHTTPRequestOperation *, NSError *))failure</pre></code></td>
      <td><code>
<pre>- (NSURLSessionDataTask *)DELETE:(NSString *)URLString
                      parameters:(NSDictionary *)parameters
                         success:(void (^)(NSHTTPURLResponse *))success
                         failure:(void (^)(NSError *))failure</pre></code></td>
    </tr>
  </tbody>
</table>

`NSURLConnection`-based request operations can still be enqueued with `-enqueueHTTPRequestOperation:` (or by adding the operation to the client's `operationQueue`), and canceled with `-cancelAllHTTPOperationsWithMethod:path:` (or by manging the `operations` property of the client's `operationQueue` manually). Request operations are still the only way to have requests batched into groups, with either `-enqueueBatchOfHTTPRequestOperationsWithRequests:progressBlock:completionBlock:` or `-enqueueBatchOfHTTPRequestOperations:progressBlock:completionBlock:`.

Another important change to `AFHTTPClient` is that a `baseURL` is no longer required during initialization. When specified, a `baseURL` will provide automatic network reachability change notifications, and allow for relative paths to be passed to HTTP verb convenience methods. Without a `baseURL`, network reachability status monitoring will not be available, and full URL strings need to be passed to convenience methods.
