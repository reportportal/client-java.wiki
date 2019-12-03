## Test case ID

`Test case ID` is a parameter that uniquely defines a test in the Report Portal. In java client it is implemented using [@TestCaseId](https://github.com/reportportal/client-java/blob/test-case-id-impl/src/main/java/com/epam/reportportal/annotations/TestCaseId.java) annotation.

It contains `value` and `parametrized` fields:

```java
  String value() default "";
  boolean parametrized() default false;
```
  
Field `value` of type `String` allows to explicitly provide `Test case ID` for a test method/case.

```java
  @TestCaseId("TNG.1.0.1")
  @Test
  public void simpleTest() {
    ...
  }
```
In case when a test method is a parametrized one, `parametrized` field should be set to `true` and one of the method parameters should be marked by `@TestCaseIdKey` annotation. In that case explicit `values`  will be ignored.

```java
  @TestCaseId(parametrized = true)
  @Test(dataProvider = "numbersProvider")
  public void parametrizedTestWithKey(@TestCaseIdKey String testCaseId, Integer expected, Integer evaluated) {
    ...
  } 
```

In case when a `Test case ID` is not provided by user it will be generated automatically. Algorithm of `Test case ID` auto-generation based on a `hashCode` of a test method `codeRef`(location in a code) and test method arguments.

```java
        # Sends "10.15.23.9" as TestCaseID
        @TestCaseId("10.15.23.9")
	public void my_belly_should_growl() {
		assertTrue(belly.growl());
        }

        # Sends "4567898765434567" as TestCaseID
        # assuming that method location in code is "com.test.stwewe.I_wait"
        # assuming that int hours = 10
	@TestCaseId(parameterized = true)
	public void I_wait(int hours) {
		belly.wait(hours);	
	}

```

