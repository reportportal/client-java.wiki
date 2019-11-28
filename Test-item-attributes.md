## Test item attributes

There are [@Attribute](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/Attribute.java), [@AttributeValue](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/AttributeValue.java), [@MultiKeyAttribute](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/MultiKeyAttribute.java) and [@MultiValueAttribute](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/MultiValueAttribute.java) annotations to attach required attributes to the `TestItem`.  
  
`@Attribute` annotation is required for attribute creation with both `key` and `value` specified.  
  
`@AttributeValue` annotation is required for attribute creation with provided `value` and `key=NULL`.  
  
`@MultiKeyAttribute` annotation is required for multiple attributes with the same `value` and different `keys` creation. This annotation is used to simplify creation of multiple attribute with the same `value` (Instead of multiple `@Attribute` annotations only one `@MultiKeyAttribute` annotation is required).  
  
`@MultiValueAttribute` annotation is required for multiple attributes with the same `key` and different `values` creation. This annotation is used to simplify creation of multiple attribute with the same `key` (Instead of multiple `@Attribute` annotations only one `@MultiValueAttribute` annotation is required). It also contains `Boolean` field `isNullKey` to declare whether provided `key` should be `NULL` or not.  
  
All these annotations should be put inside [@Attributes](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/Attributes.java) annotation that is parsed using [AttributeParser method](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/utils/AttributeParser.java#L80).  
  
Test methods should be marked with `@Attributes` annotation with provided values so java-agent will retrieve method's annotation during execution and pass it into the `AttributeParser`.