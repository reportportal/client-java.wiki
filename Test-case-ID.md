## Test case ID

`Test case ID` is a parameter that uniquely defines a test in the Report Portal. In java client it is implemented using [@TestCaseId](https://github.com/reportportal/client-java/blob/test-case-id-impl/src/main/java/com/epam/reportportal/annotations/TestCaseId.java) annotation.  
It contains `value` and `parametrized` fields. Field `value` of type `Integer` allows to explicitly provide `Test case ID` for a test method. In case when test method is parametrized `parametrized` field value of type `Boolean` should be set to `true`, so `value` will be ignored and `Test case ID` will be calculated as `hashCode` of test method `codeRef` and test method `arguments` 
