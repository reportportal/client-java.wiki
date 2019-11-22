## Item tree reporter
  
[ItemTreeReporter](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/ItemTreeReporter.java) is required for sending requests to the Report Portal instance right from the test context using [TestItemTree](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java)([wiki](https://github.com/reportportal/client-java/wiki/Test-item-tree)) content.  
  
Method for new `TestItem` under the provided `TestItemLeaf's` parent creation:

    public static Maybe<String> startItem(ReportPortalClient reportPortalClient, final StartTestItemRQ startTestItemRQ, final Maybe<String> launchId, final TestItemTree.TestItemLeaf testItemLeaf)

Method for new `TestItem` under the provided `TestItemLeaf's` parent creation with returned `Maybe<String>` content processor represented as `Consumer<String>`:

    public static Maybe<String> startItem(final ReportPortalClient reportPortalClient, final StartTestItemRQ startTestItemRQ, final Maybe<String> launchId, final TestItemTree.TestItemLeaf testItemLeaf, Consumer<String> resultConsumer)

Method to send `TestItem` finish request:

    public static Maybe<OperationCompletionRS> finishItem(final ReportPortalClient reportPortalClient, final FinishTestItemRQ finishTestItemRQ, final Maybe<String> launchId, final TestItemTree.TestItemLeaf testItemLeaf)

Methods to attach `Log` to the provided `TestItemLeaf` entity in the Report Portal instance:

    public static boolean sendLog(final ReportPortalClient reportPortalClient, final String level, final String message, final Date logTime,TestItemTree.TestItemLeaf testItemLeaf)
    public static boolean sendLog(final ReportPortalClient reportPortalClient, final String level, final String message, final Date logTime, TestItemTree.TestItemLeaf testItemLeaf, Consumer<EntryCreatedAsyncRS> batchSaveOperatingRSConsumer)
    public static boolean sendLog(final ReportPortalClient reportPortalClient, final String level, final String message, final Date logTime, final File file, TestItemTree.TestItemLeaf testItemLeaf)
    public static boolean sendLog(final ReportPortalClient reportPortalClient, final String level, final String message, final Date logTime, final File file, TestItemTree.TestItemLeaf testItemLeaf, Consumer<BatchSaveOperatingRS> batchSaveOperatingRSConsumer)

All arguments for `ItemTreeReporter` methods should be created by agent and then required method should be invoked.