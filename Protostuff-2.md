Ideas/TODOs for protostuff-2.0
==============================

New syntax
----------

Protostuff 2 will use `proto3` as base syntax for proto files. `proto2` will not be supported.

Java
----

TODO: What java version can we use to be compatible with android?

Libraries
---------

* ANTLR 4
* StringTemplate 4

Support for protobuf "packed" fields
------------------------------------

Add full support (serialization/deserialization) for protobuf packed repeated fields.
Documentation: https://developers.google.com/protocol-buffers/docs/encoding
Deserialization implemented in https://github.com/protostuff/protostuff/pull/44

Current `Output` interface does not allow to implement support for packed fields in efficient manner. 
As one of solutions, we must change `Output` interface - instead of 

```java
public void writeXXX(int fieldNumber, T value, boolean repeated)
```

need to introduce two methods:

```java
public void writeXXX(int fieldNumber, T value)
public void writeXXX(int fieldNumber, List<T> values)
```

In this case second method is a good place to put all packing logic. 
Original issue: https://github.com/protostuff/protostuff/issues/56

Better support for unit testing
-------------------------------

Do not use system properties for input/output behavior manipulation, as it greatly complicates testing.
https://github.com/protostuff/protostuff/blob/45b620dfe482bb1a20640bd0a6dcfcbc128e74b5/protostuff-runtime/src/main/java/io/protostuff/runtime/RuntimeEnv.java
Original issue: https://github.com/protostuff/protostuff/issues/69