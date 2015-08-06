## Overview

Protostuff provides very basic support for services:

* `protostuff-compiler` can be used for [service code generation](https://github.com/kshchepanovskyi/protostuff-rpc-example/blob/master/README.md);
* `protostuff-api` provides annotations for storing meta-information from proto file in generated java class/interface. 

Before describing service annotations, we should define few terms.

**Service namespace** is a string that identifies particular service.

**RPC request qualifier** is a string used for mapping request to a particular method in the service.

**RPC response qualifier** is a string used for mapping response to a particular method in the service.  

Request and response qualifiers serve two purposes:

1. They are used for mapping message to a service method.
2. They are used for message deserialization.

All request and response qualifiers should be unique.

## Service annotations

* `@Service` - used for specifying service namespace.
* `@Rpc` - marker annotation, indicates that an annotated method is a rpc service method.
* `@Request`, `@Response` - used for specifying rpc method request and response qualifiers.


Consider following example:

```proto
package foo;

service Bar {
    rpc DoWork(Request) returns(Response);
}
```

Service namespace is formed as a `package + '.' + service name`.
In the example above, service namespace is `foo.Bar`.

Request and response qualifiers are generated using rpc method name.
Request qualifier is formed as `service namespace + '/' + method name + 'Request'`.
Response qualifier is formed as `service namespace + '/' + method name + 'Response'`.
In the example above, request/response qualifiers are `foo.Bar/DoWorkRequest` and
`foo.Bar/DoWorkResponse`.

Java code, generated using this example might look like this:

```java
package foo;

// ...

@Service("foo.Bar")
public interface Bar {
    
    @Rpc
    @Request("doWorkRequest")
    @Response("doWorkResponse")
    ListenableFuture<Response> doWork(Request request);
}
```
