## Test item tree  
  
[TestItemTree](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java) is a core element for callback reporting. It contains `Launch` reference:

```java
    private Maybe<String> launchId
```

And `Map` with `TestItems` hierarchical structure having [ItemTreeKey](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java#L74) as key and [ItemTreeLeaf](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/tree/TestItemTree.java#L137) as value:

```java
    private final Map<ItemTreeKey, TestItemLeaf> testItems
```

`Launch` reference should be set after receiving `Maybe<String>` from [start launch method](https://github.com/reportportal/client-java/blob/item-ids-holding-impl/src/main/java/com/epam/reportportal/service/Launch.java#L38) using:

```java
    public void setLaunchId(Maybe<String> launchId)
```

During test run `TestItems` structure should be retrieved using:

```java
    public Map<ItemTreeKey, TestItemLeaf> getTestItems()
```

`ItemTreeKey` ([wiki](https://github.com/reportportal/client-java/wiki/ItemTreeKey)) and `TestItemLeaf` ([wiki](https://github.com/reportportal/client-java/wiki/TestItemLeaf)) should be created and put in the retrieved hierarchy `Map` 
