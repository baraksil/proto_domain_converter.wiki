# Usage
There are several annotations which maps between the application domain objects and the the protobuf generated objects. These annotations should be added to the domain classes and they map to the corresponding protobuf definitions.
During pre-compilation these annotations are processed, and a new class is generated: *com.forescout.proto.domainconverter.generated.ProtoDomainConverter*.

This class has "toProto" and "toDomain" methods for each annotated class. In your application you should use these methods for the conversion.

## Basic Mapping

The most important annotations are [_@ProtoClass_](https://github.com/baraksil/proto_domain_converter/blob/main/src/main/java/com/forescout/proto/domainconverter/annotations/ProtoClass.java) and [@ProtoField](https://github.com/baraksil/proto_domain_converter/blob/main/src/main/java/com/forescout/proto/domainconverter/annotations/ProtoField.java)

_@ProtoClass_ maps between the domain class and the protobuf generated class. _@ProtoField_ maps between the domain field and a corresponding protobuf field within this classes. It is assumed that the domain class has standard getter and setter for this field.

Example:

**java**
```java
@ProtoClass(protoClass = StringProto.class)
public class StringDomain {
    @ProtoField
    private String stringValue;
}
```
**protobuf**
```proto
message StringProto {
    string string_value = 6;
}
```