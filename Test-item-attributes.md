## Test item attributes

There are [@Attribute](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/Attribute.java), [@AttributeValue](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/AttributeValue.java), [@MultiKeyAttribute](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/MultiKeyAttribute.java) and [@MultiValueAttribute](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/MultiValueAttribute.java) annotations to attach required attributes to the `TestItem`.  

All these annotations should be put inside [@Attributes](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/annotations/attribute/Attributes.java) annotation that is parsed using [AttributeParser method](https://github.com/reportportal/client-java/blob/develop/src/main/java/com/epam/reportportal/utils/AttributeParser.java#L80).  

```java
        @Test
	@Attributes(attributes = { @Attribute(key = "key", value = "value") })
	public void first() {
		Assert.assertEquals(1, 1);
	}
```

Result:
![](https://github.com/reportportal/examples-java/blob/attributes-examples-update/example-testng-logback/screenshots/first.png)
  
`@Attribute` annotation is required for attribute creation with both `key` and `value` specified.  
  
`@AttributeValue` annotation is required for attribute creation with provided `value` and `key=NULL`.  

```java
        @Test
	@Attributes(attributeValues = { @AttributeValue(value = "value") })
	public void second() {
		Assert.assertEquals(1, 1);
	}
```

Result:
![](https://github.com/reportportal/examples-java/blob/attributes-examples-update/example-testng-logback/screenshots/second.png)
  
`@MultiKeyAttribute` annotation is required for multiple attributes with the same `value` and different `keys` creation. This annotation is used to simplify creation of multiple attribute with the same `value` (Instead of multiple `@Attribute` annotations only one `@MultiKeyAttribute` annotation is required).  

```java
        @Test
	@Attributes(multiKeyAttributes = { @MultiKeyAttribute(keys = { "k1", "k2" }, value = "v") })
	public void third() {
		Assert.assertEquals(1, 1);
	}
```

Result:
![](https://github.com/reportportal/examples-java/blob/attributes-examples-update/example-testng-logback/screenshots/third.png)  

`@MultiValueAttribute` annotation is required for multiple attributes with the same `key` and different `values` creation. This annotation is used to simplify creation of multiple attribute with the same `key` (Instead of multiple `@Attribute` annotations only one `@MultiValueAttribute` annotation is required). It also contains `Boolean` field `isNullKey` to declare whether provided `key` should be `NULL` or not.  

```java
        //with provided key
        @Test
	@Attributes(multiValueAttributes = { @MultiValueAttribute(key = "k", values = { "v1", "v2" }) })
	public void fourth() {
		Assert.assertEquals(1, 1);
	}

        //with NULL key
        @Test
	@Attributes(multiValueAttributes = { @MultiValueAttribute(isNullKey = true, values = { "v1", "v2" }) })
	public void fifth() {
		Assert.assertEquals(1, 1);
	}
```

Result with key:
![](https://github.com/reportportal/examples-java/blob/attributes-examples-update/example-testng-logback/screenshots/fourth.png)  
Result without key:
![](https://github.com/reportportal/examples-java/blob/attributes-examples-update/example-testng-logback/screenshots/fifth.png) 

Test methods should be marked with `@Attributes` annotation with provided values so java-agent will retrieve method's annotation during execution and pass it into the `AttributeParser`.  
  
You can combine multiple types of attributes within one `@Attributes` annotation:

```java
        @Test
	@Attributes(attributes = { @Attribute(key = "key1", value = "value1"),
			@Attribute(key = "key2", value = "value2") }, multiKeyAttributes = { @MultiKeyAttribute(keys = { "k1", "k2" }, value = "v") })
	public void sixth() {
		Assert.assertEquals(1, 1);
	}
```

Result:
![](https://github.com/reportportal/examples-java/blob/attributes-examples-update/example-testng-logback/screenshots/sixth.png)