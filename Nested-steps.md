## Nested steps

Let's pretend we have a test for some products ordering flow:  

```java

        @Test
	void orderProductsTest() {

		final Integer productCount = 5;
		final Double price = 3.0;
		final Double totalPrice = price * productCount;

		LOGGER.info("Main page displayed");

		OrderingSimulator.logIn();
		LOGGER.info("User logged in");

		List<String> products = OrderingSimulator.getProducts();
		LOGGER.info("Products page opened");

		String product = OrderingSimulator.chooseProduct();
		LOGGER.info("Product click event");

		LOGGER.info(productCount + " products selected");

		OrderingSimulator.addProduct(product, productCount);
		LOGGER.info(productCount + " products added to the cart");
		Assert.assertEquals(5, productCount.intValue());

		OrderingSimulator.doPayment(totalPrice);
		LOGGER.info("Successful payment");

		OrderingSimulator.logOut();
		LOGGER.info("User logged out");
	}

```

After running this method with our listener we have next results on the Report Portal page:  

![logs](https://github.com/reportportal/examples-java/blob/nested-steps-example/example-testng-logback/src/main/resources/results/nested_steps_1.png)  

Pretty much stuff with different logic is included in the one single test method. So we can move different operations to separate methods:  

```java

        @Test
	void orderProductsTest() {

		final Integer productCount = 5;
		final Double price = 3.0;
		final Double totalPrice = price * productCount;

		navigateToMainPage();
		login();
		navigateToProductsPage();
		addProductToCart(productCount);
		pay(totalPrice);
		logout();
	}

	public void navigateToMainPage() {
		LOGGER.info("Main page displayed");
	}

	public void login() {
		OrderingSimulator.logIn();
		LOGGER.info("User logged in");
	}

	public void navigateToProductsPage() {
		List<String> products = OrderingSimulator.getProducts();
		LOGGER.info("Products page opened");
	}

	public void addProductToCart(Integer count) {
		String product = clickOnProduct();
		selectProductsCount(count);
		clickCartButton(product, count);
	}

	private String clickOnProduct() {
		LOGGER.info("Product click event");
		return OrderingSimulator.chooseProduct();
	}

	private void selectProductsCount(Integer count) {
		LOGGER.info(count + " products selected");
	}

	private void clickCartButton(String product, Integer productCount) {
		OrderingSimulator.addProduct(product, productCount);
		LOGGER.info(productCount + " products added to the cart");
		Assert.assertEquals(5, productCount.intValue());
	}

	public void pay(Double totalPrice) {
		OrderingSimulator.doPayment(totalPrice);
		LOGGER.info("Successful payment");
	}

	public void logout() {
		OrderingSimulator.logOut();
		LOGGER.info("User logged out");
	}

``` 

Much better, but result on the Report Portal looks the same. So we grouped our logic by methods but we cannot see our grouping on the view. That's a problem. And we can solve it using [@Step annotation](https://github.com/reportportal/client-java/blob/master/src/main/java/com/epam/reportportal/annotations/Step.java).  
  
------- Annotation description --------  
  
So now we can update our test with `@Step` annotation and get a view that matches with our grouping:  

```java

        @Test
	void orderProductsTest() {

		final Integer productCount = 5;
		final Double price = 3.0;
		final Double totalPrice = price * productCount;

		navigateToMainPage();
		login();
		navigateToProductsPage();
		addProductToCart(productCount);
		pay(totalPrice);
		logout();
	}

	@Step
	public void navigateToMainPage() {
		LOGGER.info("Main page displayed");
	}

	@Step
	public void login() {
		OrderingSimulator.logIn();
		LOGGER.info("User logged in");
	}

	@Step
	public void navigateToProductsPage() {
		List<String> products = OrderingSimulator.getProducts();
		LOGGER.info("Products page opened");
	}

	@Step("Add {count} products to the cart")
	public void addProductToCart(Integer count) {
		String product = clickOnProduct();
		selectProductsCount(count);
		clickCartButton(product, count);
	}

	@Step
	private String clickOnProduct() {
		LOGGER.info("Product click event");
		return OrderingSimulator.chooseProduct();
	}

	@Step("{method} with {count} products")
	private void selectProductsCount(Integer count) {
		LOGGER.info(count + " products selected");
	}

	@Step("{productCount} products added")
	private void clickCartButton(String product, Integer productCount) {
		OrderingSimulator.addProduct(product, productCount);
		LOGGER.info(productCount + " products added to the cart");
		Assert.assertEquals(5, productCount.intValue());
	}

	@Step("Payment step with price = {totalPrice}")
	public void pay(Double totalPrice) {
		OrderingSimulator.doPayment(totalPrice);
		LOGGER.info("Successful payment");
	}

	@Step
	public void logout() {
		OrderingSimulator.logOut();
		LOGGER.info("User logged out");
	}

```

Results on the Report Portal page:  

![nested](https://github.com/reportportal/examples-java/blob/nested-steps-example/example-testng-logback/src/main/resources/results/nested_steps_2.png)  
  
Now we have a view where we can show/hide required steps by clicking on them.
