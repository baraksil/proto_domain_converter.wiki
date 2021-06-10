# Usage
There are several annotations which maps between the application domain objects and the the protobuf generated objects. These annotations should be added to the domain classes and they map to the corresponding protobuf definitions.
During pre-compilation these annotations are processed, and a new class is generated: *com.forescout.proto.domainconverter.generated.ProtoDomainConverter*.

This class has "toProto" and "toDomain" methods for each annotated class. In your application you should use these methods for the conversion.

## Mapping
### Basic
The most important annotations are [_@ProtoClass_](https://github.com/baraksil/proto_domain_converter/blob/main/src/main/java/com/forescout/proto/domainconverter/annotations/ProtoClass.java) and [_@ProtoField_](https://github.com/baraksil/proto_domain_converter/blob/main/src/main/java/com/forescout/proto/domainconverter/annotations/ProtoField.java)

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
### Different Field Names
If the field names don't match it is possible to specify a name.

**java**
```java
@ProtoClass(protoClass = StringProto.class)
public class StringDomain {
    @ProtoField(protoName = "some_value")
    private String stringValue;
}
```
**protobuf**
```proto
message StringProto {
    string some_value = 1;
}
```
### Field Value Manipulation
Sometime it is desired to apply some manipulation on the field value before assigning the value.
It is possible to do by implementing the interface [_TypeConverter_](https://github.com/baraksil/proto_domain_converter/blob/main/src/main/java/com/forescout/proto/domainconverter/custom/TypeConverter.java) and the annotation [_@ProtoConverter_](https://github.com/baraksil/proto_domain_converter/blob/main/src/main/java/com/forescout/proto/domainconverter/annotations/ProtoConverter.java)