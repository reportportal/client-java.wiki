## Test item leaf  
  
[TestItemLeaf](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java#L137) represents `TestItem` reported to the Report Portal instance. It contains `itemId` field to provide reference to the `TestItem`:

```java
    private final Maybe<String> itemId;    
  
    public Maybe<String> getItemId() {
			return itemId;
		}
```

`childItems` field is required for retrieving descendants of current `TestItemLeaf`:

```java
    private final Map<ItemTreeKey, TestItemLeaf> childItems;    
  
    public Map<ItemTreeKey, TestItemLeaf> getChildItems() {
			return childItems;
		}
```

These fields are mandatory. Field `parentId` is required for accessing ancestor `id` of current `TestItem` and may be `NULL` if current `TestItemLeaf` represents `root TestItem`:

```java
    @Nullable
    private Maybe<String> parentId;    

    @Nullable
    public Maybe<String> getParentId() {
			return parentId;
		}
```

Field `finishResponse` contains `Maybe<OperationCompletionRS>` with response message of successfully finished `TestItem` that should be initialized after calling [finish test item method](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/Launch.java#L80) by agent and required to provide correct finish `TestItem` requests order (using [ItemTreeReporter](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/ItemTreeReporter.java)([wiki](https://github.com/reportportal/client-java/wiki/Item-tree-reporter))):

```java
    @Nullable
    private Maybe<OperationCompletionRS> finishResponse;    

    @Nullable
    public Maybe<OperationCompletionRS> getFinishResponse() {
			return finishResponse;
		}
```

Mandatory and optional fields may be initialized using one of the following constructors:

```java
    private TestItemLeaf(Maybe<String> itemId, int expectedChildrenCount) {
			this.itemId = itemId;
			this.childItems = new ConcurrentHashMap<ItemTreeKey, TestItemLeaf>(expectedChildrenCount);
		}

    private TestItemLeaf(Maybe<String> itemId, ConcurrentHashMap<ItemTreeKey, TestItemLeaf> childItems) {
			this.itemId = itemId;
			this.childItems = childItems;
		}

    private TestItemLeaf(@Nullable Maybe<String> parentId, Maybe<String> itemId, int expectedChildrenCount) {
			this(itemId, expectedChildrenCount);
			this.parentId = parentId;
		}

    private TestItemLeaf(@Nullable Maybe<String> parentId, Maybe<String> itemId,
				ConcurrentHashMap<ItemTreeKey, TestItemLeaf> childItems) {
			this(itemId, childItems);
			this.parentId = parentId;
		}
```

All constructors have private access and can be called only from [TestItemTree](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java)([wiki](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java)) static methods:

```java
    public static TestItemTree.TestItemLeaf createTestItemLeaf(Maybe<String> itemId, int expectedChildrenCount) {
		return new TestItemTree.TestItemLeaf(itemId, expectedChildrenCount);
	}

    public static TestItemTree.TestItemLeaf createTestItemLeaf(Maybe<String> parentId, Maybe<String> itemId, int expectedChildrenCount) {
		return new TestItemTree.TestItemLeaf(parentId, itemId, expectedChildrenCount);
	}

    public static TestItemTree.TestItemLeaf createTestItemLeaf(Maybe<String> itemId,
			ConcurrentHashMap<ItemTreeKey, TestItemLeaf> childItems) {
		return new TestItemTree.TestItemLeaf(itemId, childItems);
	}

    public static TestItemTree.TestItemLeaf createTestItemLeaf(Maybe<String> parentId, Maybe<String> itemId,
			ConcurrentHashMap<ItemTreeKey, TestItemLeaf> childItems) {
		return new TestItemTree.TestItemLeaf(parentId, itemId, childItems);
	}
```