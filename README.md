# BDD Cucumber Automation Framework

![Java](https://img.shields.io/badge/Java-11+-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Cucumber](https://img.shields.io/badge/Cucumber-7.x-23D96C?style=flat-square&logo=cucumber&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4.x-43B02A?style=flat-square&logo=selenium&logoColor=white)
![RestAssured](https://img.shields.io/badge/RestAssured-5.x-4CAF50?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-3.x-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

Enterprise **BDD automation framework** using **Cucumber 7 + RestAssured + Selenium**. Business-readable Gherkin scenarios for both UI and API layers. Built for enterprise e-commerce platforms at Publicis Sapient with support for parallel execution, intelligent tagging, and living documentation.

---

## Framework Philosophy

BDD connects business requirements directly to automated tests through **Gherkin language**:

- **Given**: Precondition / system state
- - **When**: User action / API call
  - - **Then**: Expected outcome / assertion
    - - **And/But**: Additional steps
     
      - This makes tests readable by developers, QA, and business stakeholders alike.
     
      - ---

      ## Architecture

      ```
      bdd-cucumber-framework/
      ├── src/
      │   ├── main/java/
      │   │   ├── pages/
      │   │   │   ├── HomePage.java
      │   │   │   ├── ProductPage.java
      │   │   │   └── CheckoutPage.java
      │   │   ├── api/
      │   │   │   ├── ProductAPI.java
      │   │   │   └── CartAPI.java
      │   │   ├── utils/
      │   │   │   ├── DriverManager.java
      │   │   │   ├── ConfigManager.java
      │   │   │   └── ScenarioContext.java    # Thread-safe scenario context
      │   │   └── hooks/
      │   │       └── Hooks.java              # @Before/@After Cucumber hooks
      │   └── test/
      │       ├── java/
      │       │   ├── runners/
      │       │   │   ├── SmokeTestRunner.java
      │       │   │   ├── RegressionTestRunner.java
      │       │   │   └── ParallelTestRunner.java
      │       │   └── stepdefs/
      │       │       ├── ProductStepDefs.java
      │       │       ├── CartStepDefs.java
      │       │       ├── CheckoutStepDefs.java
      │       │       └── APIStepDefs.java
      │       └── resources/
      │           └── features/
      │               ├── ui/
      │               │   ├── product_search.feature
      │               │   ├── cart_management.feature
      │               │   └── checkout.feature
      │               └── api/
      │                   ├── product_api.feature
      │                   └── order_api.feature
      ├── reports/                            # Cucumber HTML reports
      ├── testng/
      │   └── cucumber-parallel.xml
      └── pom.xml
      ```

      ---

      ## Quick Start

      ```bash
      # Run smoke tests
      mvn test -Dcucumber.filter.tags="@smoke" -Dbrowser=chrome -Denv=staging

      # Run full regression
      mvn test -Dcucumber.filter.tags="@regression" -Dbrowser=chrome

      # Run parallel (4 threads)
      mvn test -Dsuite=testng/cucumber-parallel.xml -Dthreads=4

      # Run API tests only
      mvn test -Dcucumber.filter.tags="@api"
      ```

      ---

      ## Feature Files

      ### Product Search (`features/ui/product_search.feature`)

      ```gherkin
      Feature: Product Search and Browsing
        As a customer
        I want to search and browse products
        So that I can find items I want to purchase

        Background:
          Given I am on the homepage

        @smoke @regression
        Scenario: Search for an existing product
          When I search for "hiking boots"
          Then I should see search results for "hiking boots"
          And the results should contain at least 5 products

        @regression
        Scenario: Filter search results by category
          When I search for "footwear"
          And I filter by category "Trail Running"
          Then all displayed products should belong to "Trail Running" category

        @regression
        Scenario Outline: Add products of different categories to cart
          When I search for "<product>"
          And I click on the first search result
          And I select size "<size>"
          And I click "Add to Cart"
          Then the cart should contain 1 item
          And the cart item name should contain "<product>"

          Examples:
            | product         | size |
            | Running Shoes   | 10   |
            | Hiking Boots    | 11   |
            | Tennis Sneakers | 9    |

        @regression
        Scenario: Product not found shows appropriate message
          When I search for "xyzproductnotexist123"
          Then I should see the message "No products found"
          And the search results should be empty
      ```

      ### Cart Management (`features/ui/cart_management.feature`)

      ```gherkin
      Feature: Shopping Cart Management
        As a customer
        I want to manage items in my shopping cart
        So that I can review and modify my order before checkout

        Background:
          Given I am logged in as a registered customer

        @smoke
        Scenario: Add item to cart and verify count
          Given I am viewing the product "Trail Running Shoes"
          When I add the product to cart
          Then the cart icon should show count "1"
          And the cart should contain "Trail Running Shoes"

        @regression
        Scenario: Remove item from cart
          Given my cart contains "Trail Running Shoes"
          When I navigate to the cart page
          And I remove "Trail Running Shoes" from the cart
          Then the cart should be empty
          And the cart icon should show count "0"

        @regression
        Scenario: Update item quantity in cart
          Given my cart contains 1 "Yoga Mat"
          When I update the quantity to 3
          Then the cart should show quantity 3 for "Yoga Mat"
          And the subtotal should reflect 3 items

        @regression
        Scenario: Persist cart across sessions
          Given my cart contains "Water Bottle"
          When I log out and log back in
          Then my cart should still contain "Water Bottle"
      ```

      ### Product API (`features/api/product_api.feature`)

      ```gherkin
      Feature: Product API Contract
        As a QA engineer
        I want to validate the Product API responses
        So that I ensure the API contract is maintained

        Background:
          Given I have a valid API authentication token

        @smoke @api
        Scenario: Get all products returns HTTP 200
          When I send a GET request to "/api/v1/products"
          Then the response status code should be 200
          And the response body should match schema "product_list_schema.json"
          And the response should contain at least 1 product

        @api
        Scenario: Create product with valid payload returns HTTP 201
          When I create a product with the following details:
            | name     | Ultralight Backpack |
            | price    | 199.99              |
            | category | Outdoor             |
            | stock    | 25                  |
          Then the response status code should be 201
          And the response should contain field "id"
          And the response "name" should be "Ultralight Backpack"

        @api
        Scenario: Request with invalid auth returns HTTP 401
          Given I have an invalid authentication token
          When I send a GET request to "/api/v1/products"
          Then the response status code should be 401
          And the response should contain error "Unauthorized"
      ```

      ---

      ## Step Definitions

      ### ProductStepDefs.java

      ```java
      package stepdefs;

      import io.cucumber.java.en.*;
      import org.testng.Assert;
      import pages.HomePage;
      import pages.ProductPage;
      import utils.DriverManager;
      import utils.ScenarioContext;

      public class ProductStepDefs {

          private final DriverManager driverManager;
          private final ScenarioContext context;
          private HomePage homePage;
          private ProductPage productPage;

          public ProductStepDefs(DriverManager driverManager, ScenarioContext context) {
              this.driverManager = driverManager;
              this.context = context;
          }

          @Given("I am on the homepage")
          public void i_am_on_homepage() {
              homePage = new HomePage(driverManager.getDriver());
              homePage.open();
              Assert.assertTrue(homePage.isLoaded(), "Homepage should be loaded");
          }

          @When("I search for {string}")
          public void i_search_for(String searchTerm) {
              homePage.searchProduct(searchTerm);
              context.set("searchTerm", searchTerm);
          }

          @Then("I should see search results for {string}")
          public void i_should_see_results_for(String searchTerm) {
              productPage = new ProductPage(driverManager.getDriver());
              Assert.assertTrue(productPage.isSearchResultsDisplayed());
              Assert.assertTrue(productPage.getSearchResultTitle().contains(searchTerm));
          }

          @Then("the results should contain at least {int} products")
          public void results_should_contain_at_least(int minCount) {
              int actualCount = productPage.getProductCount();
              Assert.assertTrue(actualCount >= minCount,
                  "Expected at least " + minCount + " products, found: " + actualCount);
          }

          @When("I click on the first search result")
          public void i_click_first_result() {
              productPage.clickFirstProduct();
              context.set("selectedProduct", productPage.getProductName());
          }

          @When("I select size {string}")
          public void i_select_size(String size) {
              productPage.selectSize(size);
          }

          @When("I click {string}")
          public void i_click(String buttonText) {
              productPage.clickButton(buttonText);
          }
      }
      ```

      ### APIStepDefs.java

      ```java
      package stepdefs;

      import io.cucumber.java.en.*;
      import io.restassured.module.jsv.JsonSchemaValidator;
      import io.restassured.response.Response;
      import api.ProductAPI;
      import org.testng.Assert;
      import utils.ScenarioContext;

      public class APIStepDefs {

          private final ScenarioContext context;
          private Response response;

          public APIStepDefs(ScenarioContext context) {
              this.context = context;
          }

          @When("I send a GET request to {string}")
          public void i_send_get_request(String path) {
              response = ProductAPI.get(path);
              context.set("response", response);
          }

          @Then("the response status code should be {int}")
          public void response_status_code_should_be(int expectedStatus) {
              Assert.assertEquals(response.getStatusCode(), expectedStatus,
                  "Expected status " + expectedStatus + " but got: " + response.getStatusCode());
          }

          @Then("the response body should match schema {string}")
          public void response_should_match_schema(String schemaFile) {
              response.then().assertThat()
                  .body(JsonSchemaValidator.matchesJsonSchemaInClasspath("schemas/" + schemaFile));
          }

          @Then("the response should contain field {string}")
          public void response_should_contain_field(String field) {
              Assert.assertNotNull(response.jsonPath().get(field),
                  "Response should contain field: " + field);
          }
      }
      ```

      ---

      ## Hooks (`hooks/Hooks.java`)

      ```java
      package hooks;

      import io.cucumber.java.*;
      import org.openqa.selenium.OutputType;
      import org.openqa.selenium.TakesScreenshot;
      import utils.DriverManager;

      public class Hooks {

          private final DriverManager driverManager;

          public Hooks(DriverManager driverManager) {
              this.driverManager = driverManager;
          }

          @Before("@ui")
          public void setupBrowser(Scenario scenario) {
              driverManager.initDriver("chrome");
          }

          @After("@ui")
          public void tearDownBrowser(Scenario scenario) {
              if (scenario.isFailed() && driverManager.getDriver() != null) {
                  byte[] screenshot = ((TakesScreenshot) driverManager.getDriver())
                      .getScreenshotAs(OutputType.BYTES);
                  scenario.attach(screenshot, "image/png", "Failure Screenshot");
              }
              driverManager.quitDriver();
          }

          @Before("@api")
          public void setupApiContext(Scenario scenario) {
              // Ensure fresh auth token for each API scenario
              // Token is cached per thread by AuthTokenManager
          }
      }
      ```

      ---

      ## Reporting

      The framework generates rich living documentation via:

      - **Cucumber HTML Report**: Step-by-step scenario results with screenshots
      - - **Extent Reports**: Executive summary with charts
        - - **Cucumber JSON**: CI integration with Jenkins/GitLab
         
          - ---

          ## Test Coverage

          | Feature | Scenarios | Tags |
          |---------|-----------|------|
          | Product Search | 8 | @smoke, @regression |
          | Cart Management | 6 | @regression |
          | Checkout Flow | 5 | @smoke, @regression |
          | User Account | 4 | @regression |
          | Product API | 7 | @api, @smoke |
          | Order API | 5 | @api |
          | **Total** | **35** | |

          ---

          ## Author

          **Anuj Gupta** — Senior QA Automation Engineer / Staff SDET
          [LinkedIn](https://linkedin.com/in/anuj-gupta-sdet) | anuj180993@gmail.com
