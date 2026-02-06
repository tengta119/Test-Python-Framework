# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a pytest-based API automation testing framework for test development (测开) positions. The framework supports YAML-driven test data, mock server integration, and comprehensive reporting.

## Running Tests

**Main entry point:**
```bash
python run.py
```

**Run specific tests:**
```bash
# Run all tests in testcase directory
pytest testcase/ -v

# Run specific test file
pytest testcase/Single\ interface/test_debug_api.py -v

# Run specific test function
pytest testcase/Single\ interface/test_debug_api.py::TestUserManager::test_add_user -v
```

**Start mock server:**
```bash
cd mock_server/api_server
python base/flask_service.py
```

The mock server runs on `http://127.0.0.1:8787` and provides various test APIs for user management, product management, order processing, and logistics operations.

## Architecture

### Data Flow

1. **Test execution** → `testcase/*.py` (pytest test files)
2. **YAML data loading** → `common/readyaml.py` (get_testcase_yaml, ReadYamlData)
3. **Request handling** → `base/apiutil.py` (RequestBase.specification_yaml)
4. **HTTP requests** → `common/sendrequest.py` (SendRequest)
5. **Assertions** → `common/assertions.py` (Assertions)
6. **Data extraction** → `extract.yaml` (stores variables for chained tests)

### Key Components

**base/apiutil.py** - Core request processing
- `RequestBase.specification_yaml()`: Main method that processes YAML test data and executes API requests
- `RequestBase.replace_load()`: Replaces `${function()}` placeholders in YAML with actual values from `DebugTalk` class
- `RequestBase.extract_data()`: Extracts values from responses using regex or JSONPath

**common/debugtalk.py** - Helper functions for YAML placeholder replacement
- Provides functions called via `${function_name()}` syntax in YAML files
- Examples: `get_extract_data()`, `md5_encryption()`, `timestamp()`, `sha1_encryption()`
- Uses Python reflection (`getattr`) to dynamically call these functions

**common/sendrequest.py** - HTTP request wrapper
- `SendRequest.run_main()`: Executes HTTP requests with full logging and Allure attachments
- Supports GET, POST methods and file uploads

**common/readyaml.py** - YAML data handling
- `get_testcase_yaml()`: Parses test case YAML files, returns `[base_info, test_case]` tuples
- `ReadYamlData`: Reads/writes extract.yaml for test data chaining

**common/assertions.py** - Assertion strategies
- `contains`: String contains assertion
- `eq`: Equality assertion
- `ne`: Not-equal assertion
- `rv`: Response value assertion
- `db`: Database assertion (via ConnectMysql)

**conf/setting.py** - Configuration
- `REPORT_TYPE`: 'allure' or 'tm' for report format
- `dd_msg`: DingTalk notification flag
- `FILE_PATH`: Centralized path definitions
- `API_TIMEOUT`: Default 60 seconds

### Session Fixtures

**testcase/conftest.py** - Session-level setup
- `system_login()`: Auto-executes login before all tests (`./data/loginName.yaml`)
- `datadb_init()`: Post-test data cleanup (commented out by default)

**conftest.py** (root) - Session hooks
- `clear_extract()`: Clears extract.yaml and temp files before test session
- `pytest_terminal_summary()`: Generates test summary and sends DingTalk notifications if enabled

## YAML Test Data Structure

```yaml
- baseInfo:
    api_name: API name
    url: /api/endpoint
    method: POST
    header:
      Content-Type: application/json
    cookies: ${get_extract_data(cookie)}  # Optional
  testCase:
    - case_name: Test case description
      data:  # or json/params
        key: value
        token: ${get_extract_data(token)}  # Dynamic data extraction
      validation:
        - contains: { 'msg': 'success' }
        - eq: { 'status_code': 200 }
      extract:  # Single value extraction
        token: $.token
      extract_list:  # Multiple values extraction
        ids: $.items[*].id
```

### Supported Data Types
- `data`: Form data (application/x-www-form-urlencoded)
- `json`: JSON body
- `params`: URL query parameters
- `files`: File upload

### Placeholder Functions
Use `${function_name(params)}` in YAML to call functions from `DebugTalk`:
- `${get_extract_data(key)}`: Get value from extract.yaml
- `${timestamp()}`: Current 10-digit timestamp
- `${md5_encryption(value)}`: MD5 hash
- `${sha1_encryption(value)}`: SHA1 hash

## Configuration Files

**conf/config.ini** - External configuration
- `[api_envi]`: API host (default: http://127.0.0.1:8787)
- `[MYSQL]`: Database connection
- `[REDIS]`: Redis connection
- `[REPORT_TYPE]`: Report format (allure/tm)

**pytest.ini** - Pytest configuration
- Python file naming: `test_*.py`
- Test naming: functions starting with `test`, classes starting with `Test`
- Warning filters configured

## Mock Server APIs

The mock server (`mock_server/api_server/base/flask_service.py`) provides:
- **User management**: `/dar/user/login`, `/dar/user/addUser`, `/dar/user/updateUser`, `/dar/user/deleteUser`, `/dar/user/queryUser`
- **Product management**: `/coupApply/cms/goodsList`, `/coupApply/cms/productDetail`
- **Shopping cart**: `/coupApply/cms/shoppingJoinCart`, `/coupApply/cms/delCart`
- **Orders**: `/coupApply/cms/placeAnOrder`, `/coupApply/cms/orderPay`, `/coupApply/cms/checkOrderStatus`
- **Logistics**: Various `/api/order/*` endpoints with JWT authentication
- **Mock data**: Stored in `mock_server/data/mockdata/` directory

Default credentials for login: `user_name=test01`, `passwd=admin123`

## Report Types

**Allure** (default):
- Reports generated in `./report/temp`
- View with `allure serve ./report/temp`
- Set `REPORT_TYPE = 'allure'` in `conf/setting.py`

**TMReport**:
- Reports generated in `./report/tmreport`
- Set `REPORT_TYPE = 'tm'` in `conf/setting.py`

## Key Design Patterns

1. **Data-driven testing**: YAML files define multiple test cases per API
2. **Session-level auth**: Login fixture runs once per test session, token stored in extract.yaml
3. **Chained tests**: Extract variables from one API response and use in subsequent requests via `${get_extract_data()}`
4. **Reflection-based replacement**: DebugTalk functions called dynamically from YAML placeholders
5. **Dual extraction modes**: `extract` for single values, `extract_list` for arrays (supports regex and JSONPath)
