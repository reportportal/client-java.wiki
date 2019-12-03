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

In case when a test method is a parametrized one, `parametrized` field should be set to `true` and one of the method parameters should be marked by [Test case id Key](https://github.com/reportportal/client-java/wiki/Test-case-ID-Key). In that case explicit `values`  will be ignored.

```java
  @TestCaseId(parametrized = true)
  @Test(dataProvider = "numbersProvider")
  public void parametrizedTestWithKey(@TestCaseIdKey String testCaseId, Integer expected, Integer evaluated) {
    ...
  } 
```

In case when a `Test case ID` is not provided by user it will be generated automatically. Algorithm of `Test case ID` auto-generation based on a `hashCode` of a test method `codeRef`(location in a code) and test method arguments.  

For example, with arguments - `testCaseId="ID123", expected=2, evaluated=2`:

```java
  //result: testCaseId="ID123" hash=69491511
  @TestCaseId(parametrized = true)
  @Test(dataProvider = "numbersProvider")
  public void parametrizedTestWithKey(@TestCaseIdKey String testCaseId, Integer expected, Integer evaluated) {
    ...
  } 

  //result: testCaseId="com.epam.reportportal.example.testng.logback.annotated.TestCaseIdTest.parametrizedTestWithKey[ID123, 2, 2]" hash=2100793217
  @Test(dataProvider = "numbersProvider")
  public void parametrizedTestWithKey(String testCaseId, Integer expected, Integer evaluated) {
    ...
  } 
```

Evaluated `Test case ID` is split on `testCaseId` and `testCaseHash` fields in a request body:

```json
   {
     ...
     "testCaseId":"providedId",
     "testCaseHash":1111111,
     ...
   }
``` 

`TestCaseId` contains explicit/generated value and will be displayed in the Report Portal, `testCaseHash` will be used in business logic operations (history view) to improve performance. 

