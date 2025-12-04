# TestNG Test Cases for Dynamic Coupon Generator

This project contains **40 simple TestNG test cases** suitable for college students.

## Test Case Categories

### 1. Folder Structure Tests (Test Cases 1-10)
- Validates that all required project folders exist
- Tests: `src/main/java`, `src/main/resources`, `src/test/java`, and all package folders

### 2. File Name Tests (Test Cases 11-20)
- Validates that all required Java files exist with correct names
- Tests: Entity files, Controller files, Service files, Configuration files

### 3. API URL Tests (Test Cases 21-28)
- Validates that API endpoint URLs are correct
- Tests: All REST API endpoint URL patterns

### 4. Status Code Tests (Test Cases 29-34)
- Validates HTTP status codes returned by API endpoints
- Tests: 200 OK, 401 Unauthorized, 404 Not Found responses

### 5. Request/Response Tests (Test Cases 35-40)
- Validates request body structure and response content
- Tests: JSON structure, token generation, content types

## How to Run Tests

### Prerequisites
1. Make sure MySQL is running
2. Start the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```
3. Wait for the application to start on port 9002

### Running Tests

#### Option 1: Using Maven
```bash
mvn test
```

#### Option 2: Using TestNG XML
```bash
mvn test -DsuiteXmlFile=src/test/resources/testng.xml
```

#### Option 3: Run from IDE
- Right-click on `testng.xml` → Run As → TestNG Suite
- Or right-click on any test class → Run As → TestNG Test

#### Option 4: Run Individual Test Class
```bash
mvn test -Dtest=FolderStructureTests
mvn test -Dtest=FileNameTests
mvn test -Dtest=ApiUrlTests
mvn test -Dtest=StatusCodeTests
mvn test -Dtest=RequestResponseTests
```

## Test Files Structure

```
src/test/java/com/dynamiccoupon/tests/
├── FolderStructureTests.java    (Test Cases 1-10)
├── FileNameTests.java            (Test Cases 11-20)
├── ApiUrlTests.java              (Test Cases 21-28)
├── StatusCodeTests.java          (Test Cases 29-34)
├── RequestResponseTests.java     (Test Cases 35-40)
└── TestRunner.java               (Test execution helper)

src/test/resources/
└── testng.xml                    (TestNG configuration)
```

## Test Results

After running tests, you will see:
- Total tests: 40
- Passed/Failed count
- Detailed report in `target/surefire-reports/` or `target/failsafe-reports/`

## Notes for Students

1. **Folder Structure Tests** don't require the server to be running
2. **FileName Tests** don't require the server to be running
3. **API URL Tests** don't require the server to be running
4. **StatusCode Tests** require the server to be running
5. **Request/Response Tests** require the server to be running

If the server is not running, some tests will fail gracefully with appropriate error messages.

## Troubleshooting

- **Tests fail with connection errors**: Make sure the Spring Boot application is running on port 9002
- **Tests fail with database errors**: Make sure MySQL is running and the database `dynamic_coupon_db` exists
- **Import errors**: Run `mvn clean install` to download all dependencies


