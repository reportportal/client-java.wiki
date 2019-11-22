## Callback reporting usefulness  
  
In some cases during test method execution different additional long-running actions may be required (video recording/downloading for example) that are executed asynchronously to not interfere with test execution. In `'After' methods` results of those actions should be attached to the `TestItem`. To provide access to the stored `TestItems` structure from the test context [TestItemTree](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java) is used and to use it's content for reporting [ItemTreeReporter](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/ItemTreeReporter.java) is used.

