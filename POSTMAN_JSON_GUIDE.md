# Postman JSON Collection Structure - Complete Guide

## Overview

This document provides a comprehensive explanation of the Postman JSON collection format, covering all aspects needed to parse, understand, and execute API requests from Postman collection files. This guide is essential for implementing the parser and understanding how Postman collections are structured.

---

## Table of Contents

1. [Collection Structure Overview](#1-collection-structure-overview)
2. [Collection Metadata (Info)](#2-collection-metadata-info)
3. [Variables System](#3-variables-system)
4. [Authentication](#4-authentication)
5. [Request Structure](#5-request-structure)
6. [URL Components](#6-url-components)
7. [Headers](#7-headers)
8. [Request Body](#8-request-body)
9. [Dynamic Fields & Variables](#9-dynamic-fields--variables)
10. [Folder Organization](#10-folder-organization)
11. [Response Examples](#11-response-examples)
12. [Schema Versions](#12-schema-versions)
13. [Parsing Strategies](#13-parsing-strategies)

---

## 1. Collection Structure Overview

### 1.1 Root Structure

A Postman collection JSON file has the following top-level structure:

```json
{
  "info": {
    // Collection metadata
  },
  "auth": {
    // Collection-level authentication (optional)
  },
  "variable": [
    // Collection-level variables (optional)
  ],
  "item": [
    // Array of requests and folders
  ]
}
```

### 1.2 Key Components

- **info**: Contains collection metadata (name, description, schema version)
- **auth**: Collection-level authentication configuration
- **variable**: Collection-level variables
- **item**: Array containing requests and folders (can be nested)

---

## 2. Collection Metadata (Info)

### 2.1 Info Object Structure

```json
{
  "info": {
    "_postman_id": "uuid-string",
    "name": "Collection Name",
    "description": "Collection description",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
    "_exporter_id": "exporter-id"
  }
}
```

### 2.2 Fields Explained

- **`_postman_id`**: Unique identifier for the collection (UUID format)
- **`name`**: Display name of the collection
- **`description`**: Optional description (can be string or object with content)
- **`schema`**: Schema URL indicating the Postman collection version
  - v2.0: `https://schema.getpostman.com/json/collection/v2.0.0/collection.json`
  - v2.1.0: `https://schema.getpostman.com/json/collection/v2.1.0/collection.json`
- **`_exporter_id`**: ID of the exporter that created the collection

### 2.3 Description Format

Description can be:
- **String**: Simple text description
- **Object**: Rich text with content and type
  ```json
  {
    "description": {
      "content": "Markdown or HTML content",
      "type": "text/markdown"
    }
  }
  ```

---

## 3. Variables System

### 3.1 Variable Structure

Variables can exist at multiple levels:
- Collection-level (in `variable` array)
- Environment-level (separate file, not in collection)
- Request-level (in individual requests)
- Local (temporary, in scripts)

### 3.2 Collection Variables

```json
{
  "variable": [
    {
      "key": "base_url",
      "value": "https://api.example.com",
      "type": "string"
    },
    {
      "key": "api_key",
      "value": "your-api-key-here",
      "type": "string"
    },
    {
      "key": "timeout",
      "value": "30",
      "type": "number"
    }
  ]
}
```

### 3.3 Variable Fields

- **`key`**: Variable name (used in `{{variable_name}}` syntax)
- **`value`**: Variable value (can be empty string)
- **`type`**: Variable type (`string`, `number`, `boolean`)
- **`disabled`**: Optional boolean to disable the variable

### 3.4 Variable Scope Priority

When resolving variables, priority order is:
1. **Local variables** (request-level, highest priority)
2. **Environment variables** (if environment is active)
3. **Collection variables** (collection-level)
4. **Global variables** (if supported)

### 3.5 Variable Usage

Variables are referenced using double curly braces:
- `{{base_url}}` - References the `base_url` variable
- `{{api_key}}` - References the `api_key` variable
- Variables can be used in:
  - URLs
  - Headers
  - Request body
  - Query parameters
  - Path parameters

---

## 4. Authentication

### 4.1 Authentication Structure

Authentication can be defined at:
- **Collection level**: Applies to all requests (unless overridden)
- **Request level**: Overrides collection-level auth

```json
{
  "auth": {
    "type": "bearer",
    "bearer": [
      {
        "key": "token",
        "value": "{{auth_token}}",
        "type": "string"
      }
    ]
  }
}
```

### 4.2 Authentication Types

#### 4.2.1 No Auth
```json
{
  "auth": {
    "type": "noauth"
  }
}
```

#### 4.2.2 Bearer Token
```json
{
  "auth": {
    "type": "bearer",
    "bearer": [
      {
        "key": "token",
        "value": "{{auth_token}}",
        "type": "string"
      }
    ]
  }
}
```
**Header**: `Authorization: Bearer {{auth_token}}`

#### 4.2.3 Basic Auth
```json
{
  "auth": {
    "type": "basic",
    "basic": [
      {
        "key": "username",
        "value": "{{username}}",
        "type": "string"
      },
      {
        "key": "password",
        "value": "{{password}}",
        "type": "string"
      }
    ]
  }
}
```
**Header**: `Authorization: Basic base64(username:password)`

#### 4.2.4 API Key
```json
{
  "auth": {
    "type": "apikey",
    "apikey": [
      {
        "key": "value",
        "value": "{{api_key}}",
        "type": "string"
      },
      {
        "key": "key",
        "value": "X-API-Key",
        "type": "string"
      },
      {
        "key": "in",
        "value": "header",
        "type": "string"
      }
    ]
  }
}
```
**Options for `in`**: `header`, `query`, `body`

#### 4.2.5 OAuth 2.0
```json
{
  "auth": {
    "type": "oauth2",
    "oauth2": [
      {
        "key": "tokenName",
        "value": "access_token",
        "type": "string"
      },
      {
        "key": "grant_type",
        "value": "authorization_code",
        "type": "string"
      },
      {
        "key": "accessTokenUrl",
        "value": "https://oauth.example.com/token",
        "type": "string"
      },
      {
        "key": "clientId",
        "value": "{{client_id}}",
        "type": "string"
      },
      {
        "key": "clientSecret",
        "value": "{{client_secret}}",
        "type": "string"
      }
    ]
  }
}
```

#### 4.2.6 Digest Auth
```json
{
  "auth": {
    "type": "digest",
    "digest": [
      {
        "key": "username",
        "value": "{{username}}",
        "type": "string"
      },
      {
        "key": "password",
        "value": "{{password}}",
        "type": "string"
      }
    ]
  }
}
```

### 4.3 Request-Level Auth Override

Requests can override collection-level auth:
```json
{
  "request": {
    "auth": {
      "type": "noauth"
    }
  }
}
```

---

## 5. Request Structure

### 5.1 Request Object

A request item in the `item` array has this structure:

```json
{
  "name": "Request Name",
  "request": {
    "method": "GET",
    "header": [],
    "url": {},
    "body": {},
    "auth": {},
    "description": ""
  },
  "response": []
}
```

### 5.2 Request Fields

- **`name`**: Display name of the request
- **`request`**: Request configuration object
- **`response`**: Array of saved response examples (optional)

### 5.3 HTTP Methods

Supported methods:
- `GET` - Retrieve data
- `POST` - Create new resource
- `PUT` - Update/replace resource
- `PATCH` - Partial update
- `DELETE` - Delete resource
- `HEAD` - Get headers only
- `OPTIONS` - Get allowed methods
- `CONNECT` - Establish tunnel
- `TRACE` - Echo request

---

## 6. URL Components

### 6.1 URL Structure

The URL can be represented in two ways:

#### 6.1.1 Raw URL String
```json
{
  "url": {
    "raw": "https://api.example.com/users/123?page=1&limit=10",
    "protocol": "https",
    "host": ["api", "example", "com"],
    "path": ["users", "123"],
    "query": [
      {
        "key": "page",
        "value": "1"
      },
      {
        "key": "limit",
        "value": "10"
      }
    ]
  }
}
```

#### 6.1.2 Structured URL
```json
{
  "url": {
    "raw": "{{base_url}}/users/{{user_id}}",
    "host": ["{{base_url}}"],
    "path": ["users", "{{user_id}}"],
    "query": [
      {
        "key": "page",
        "value": "1",
        "disabled": false
      },
      {
        "key": "limit",
        "value": "10",
        "description": "Number of items per page"
      }
    ]
  }
}
```

### 6.2 URL Components Explained

- **`raw`**: Complete URL string (may contain variables)
- **`protocol`**: `http` or `https`
- **`host`**: Array of host segments (e.g., `["api", "example", "com"]`)
- **`path`**: Array of path segments (e.g., `["users", "123"]`)
- **`query`**: Array of query parameters
- **`variable`**: Path variables (e.g., `/users/:id`)

### 6.3 Query Parameters

```json
{
  "query": [
    {
      "key": "page",
      "value": "1",
      "disabled": false,
      "description": "Page number"
    },
    {
      "key": "limit",
      "value": "10",
      "disabled": false
    },
    {
      "key": "filter",
      "value": "",
      "disabled": true
    }
  ]
}
```

**Fields:**
- **`key`**: Parameter name
- **`value`**: Parameter value (can be empty)
- **`disabled`**: If true, parameter is not included in request
- **`description`**: Optional description

### 6.4 Path Variables

```json
{
  "url": {
    "raw": "https://api.example.com/users/:id",
    "path": ["users", ":id"],
    "variable": [
      {
        "key": "id",
        "value": "123",
        "type": "string"
      }
    ]
  }
}
```

Path variables are replaced in the URL:
- `:id` → replaced with variable value
- Final URL: `https://api.example.com/users/123`

---

## 7. Headers

### 7.1 Header Structure

```json
{
  "header": [
    {
      "key": "Content-Type",
      "value": "application/json",
      "type": "text"
    },
    {
      "key": "Authorization",
      "value": "Bearer {{auth_token}}",
      "type": "text"
    },
    {
      "key": "Accept",
      "value": "application/json",
      "type": "text",
      "disabled": false
    }
  ]
}
```

### 7.2 Header Fields

- **`key`**: Header name (case-insensitive)
- **`value`**: Header value (can contain variables)
- **`type`**: Usually `"text"`
- **`disabled`**: If true, header is not sent

### 7.3 Common Headers

- **Content-Type**: `application/json`, `application/xml`, `multipart/form-data`, etc.
- **Accept**: Response content type preference
- **Authorization**: Authentication token
- **User-Agent**: Client identification
- **Custom Headers**: Any custom headers defined by the API

---

## 8. Request Body

### 8.1 Body Structure

The body is only present for methods that support it (POST, PUT, PATCH):

```json
{
  "body": {
    "mode": "raw",
    "raw": "{\n  \"name\": \"John\",\n  \"email\": \"john@example.com\"\n}",
    "options": {
      "raw": {
        "language": "json"
      }
    }
  }
}
```

### 8.2 Body Modes

#### 8.2.1 Raw Mode

```json
{
  "body": {
    "mode": "raw",
    "raw": "{\n  \"name\": \"John\"\n}",
    "options": {
      "raw": {
        "language": "json"
      }
    }
  }
}
```

**Language Options:**
- `json` - JSON format
- `xml` - XML format
- `text` - Plain text
- `javascript` - JavaScript code
- `html` - HTML content

#### 8.2.2 Form-Data Mode

```json
{
  "body": {
    "mode": "formdata",
    "formdata": [
      {
        "key": "name",
        "value": "John",
        "type": "text"
      },
      {
        "key": "email",
        "value": "john@example.com",
        "type": "text"
      },
      {
        "key": "avatar",
        "value": "",
        "type": "file",
        "src": "/path/to/file.jpg"
      }
    ]
  }
}
```

**Field Types:**
- `text` - Text input
- `file` - File upload
- `disabled` - Disabled field

#### 8.2.3 URL-Encoded Mode

```json
{
  "body": {
    "mode": "urlencoded",
    "urlencoded": [
      {
        "key": "name",
        "value": "John",
        "type": "text"
      },
      {
        "key": "email",
        "value": "john@example.com",
        "type": "text"
      }
    ]
  }
}
```

**Content-Type**: `application/x-www-form-urlencoded`

#### 8.2.4 Binary Mode

```json
{
  "body": {
    "mode": "file",
    "file": {
      "src": "/path/to/file.bin"
    }
  }
}
```

#### 8.2.5 GraphQL Mode

```json
{
  "body": {
    "mode": "graphql",
    "graphql": {
      "query": "query { user(id: 1) { name email } }",
      "variables": "{\n  \"id\": 1\n}"
    }
  }
}
```

---

## 9. Dynamic Fields & Variables

### 9.1 Variable Syntax

Variables use double curly braces: `{{variable_name}}`

**Examples:**
- `{{base_url}}` - Collection variable
- `{{auth_token}}` - Environment variable
- `{{user_id}}` - Request variable

### 9.2 Postman Dynamic Variables

Postman provides built-in dynamic variables:

#### 9.2.1 Timestamp
- `{{$timestamp}}` - Current Unix timestamp (seconds)
- `{{$isoTimestamp}}` - ISO 8601 timestamp

#### 9.2.2 Random Values
- `{{$randomInt}}` - Random integer (0-1000)
- `{{$randomUUID}}` - Random UUID
- `{{$guid}}` - GUID (similar to UUID)
- `{{$randomAlphaNumeric}}` - Random alphanumeric string
- `{{$randomBoolean}}` - Random boolean (true/false)

#### 9.2.3 Random Data
- `{{$randomFirstName}}` - Random first name
- `{{$randomLastName}}` - Random last name
- `{{$randomFullName}}` - Random full name
- `{{$randomEmail}}` - Random email address
- `{{$randomPhoneNumber}}` - Random phone number
- `{{$randomCity}}` - Random city name
- `{{$randomCountry}}` - Random country name

#### 9.2.4 Colors
- `{{$randomColor}}` - Random color name
- `{{$randomHexColor}}` - Random hex color code
- `{{$randomRGBColor}}` - Random RGB color

#### 9.2.5 Other
- `{{$randomIP}}` - Random IP address
- `{{$randomMACAddress}}` - Random MAC address
- `{{$randomUserAgent}}` - Random user agent string

### 9.3 Variable Resolution

**Resolution Process:**
1. Extract all `{{variable}}` patterns from text
2. Check variable in order of priority:
   - Local variables (request-level)
   - Environment variables
   - Collection variables
   - Dynamic variables (Postman built-in)
3. Replace variable with value
4. Handle undefined variables (show warning or use empty string)

**Example:**
```
URL: {{base_url}}/users/{{user_id}}?token={{auth_token}}
Variables:
  - base_url: "https://api.example.com"
  - user_id: "123"
  - auth_token: "abc123xyz"

Resolved: https://api.example.com/users/123?token=abc123xyz
```

### 9.4 Variable in Different Contexts

**In URL:**
```json
{
  "url": {
    "raw": "{{base_url}}/users/{{user_id}}"
  }
}
```

**In Headers:**
```json
{
  "header": [
    {
      "key": "Authorization",
      "value": "Bearer {{auth_token}}"
    }
  ]
}
```

**In Body:**
```json
{
  "body": {
    "mode": "raw",
    "raw": "{\n  \"user_id\": \"{{user_id}}\",\n  \"timestamp\": \"{{$timestamp}}\"\n}"
  }
}
```

**In Query Parameters:**
```json
{
  "query": [
    {
      "key": "api_key",
      "value": "{{api_key}}"
    }
  ]
}
```

---

## 10. Folder Organization

### 10.1 Folder Structure

Folders are items that contain other items:

```json
{
  "item": [
    {
      "name": "Authentication",
      "item": [
        {
          "name": "Login",
          "request": { ... }
        },
        {
          "name": "Register",
          "request": { ... }
        }
      ]
    },
    {
      "name": "Users",
      "item": [
        {
          "name": "Get All Users",
          "request": { ... }
        }
      ]
    }
  ]
}
```

### 10.2 Nested Folders

Folders can be nested to any depth:

```json
{
  "name": "API v1",
  "item": [
    {
      "name": "Users",
      "item": [
        {
          "name": "Public",
          "item": [
            {
              "name": "Get Public Profile",
              "request": { ... }
            }
          ]
        }
      ]
    }
  ]
}
```

### 10.3 Folder vs Request

**Folder:**
- Has `item` array (contains other items)
- No `request` object
- Can contain folders and requests

**Request:**
- Has `request` object
- No `item` array
- Represents an actual API endpoint

### 10.4 Recursive Parsing

To extract all requests from nested folders:

```python
def extract_requests(items):
    requests = []
    for item in items:
        if 'request' in item:
            # It's a request
            requests.append(item)
        elif 'item' in item:
            # It's a folder, recurse
            requests.extend(extract_requests(item['item']))
    return requests
```

---

## 11. Response Examples

### 11.1 Response Structure

Saved responses are stored in the `response` array:

```json
{
  "name": "Login",
  "request": { ... },
  "response": [
    {
      "name": "Success",
      "originalRequest": { ... },
      "status": "OK",
      "code": 200,
      "_postman_previewlanguage": "json",
      "header": [
        {
          "key": "Content-Type",
          "value": "application/json"
        }
      ],
      "cookie": [],
      "body": "{\n  \"token\": \"abc123\",\n  \"user\": { ... }\n}"
    }
  ]
}
```

### 11.2 Response Fields

- **`name`**: Response example name
- **`originalRequest`**: The request that generated this response
- **`status`**: Status text (e.g., "OK", "Created")
- **`code`**: HTTP status code (200, 404, 500, etc.)
- **`header`**: Response headers array
- **`cookie`**: Response cookies array
- **`body`**: Response body (string)
- **`_postman_previewlanguage`**: Body format (json, xml, text, etc.)

---

## 12. Schema Versions

### 12.1 Version Detection

The schema version is indicated in the `info.schema` field:

- **v2.0**: `https://schema.getpostman.com/json/collection/v2.0.0/collection.json`
- **v2.1.0**: `https://schema.getpostman.com/json/collection/v2.1.0/collection.json`

### 12.2 Key Differences

**v2.0 vs v2.1.0:**
- Mostly compatible, minor structural differences
- v2.1.0 has enhanced description support
- v2.1.0 has improved variable handling
- Both versions use similar structure for requests

### 12.3 Parsing Strategy

1. Detect schema version from `info.schema`
2. Use version-specific parser if needed
3. Handle version-specific fields gracefully
4. Normalize to common internal format

---

## 13. Parsing Strategies

### 13.1 Complete Parsing Flow

1. **Load JSON File**
   - Read and parse JSON
   - Validate structure
   - Handle parsing errors

2. **Extract Metadata**
   - Collection name, description
   - Schema version
   - Collection ID

3. **Extract Variables**
   - Collection-level variables
   - Store for resolution

4. **Extract Authentication**
   - Collection-level auth
   - Store for default auth

5. **Extract Requests (Recursive)**
   - Traverse `item` array
   - Handle nested folders
   - Extract all requests
   - Preserve folder hierarchy

6. **Parse Each Request**
   - Extract method, URL, headers, body
   - Extract request-level auth (if present)
   - Extract request-level variables (if present)
   - Store in request model

7. **Resolve Variables**
   - Identify all variables in request
   - Resolve in order of priority
   - Replace variables with values
   - Handle undefined variables

8. **Build HTTP Request**
   - Construct final URL
   - Build headers
   - Build body
   - Apply authentication

### 13.2 Variable Resolution Strategy

**Step 1: Identify Variables**
- Find all `{{variable}}` patterns
- Extract variable names
- Track variable locations (URL, headers, body)

**Step 2: Resolve Variables**
- Check local variables first
- Check environment variables
- Check collection variables
- Check dynamic variables
- Use empty string or placeholder if undefined

**Step 3: Replace Variables**
- Replace in URL
- Replace in headers
- Replace in body (all modes)
- Replace in query parameters

### 13.3 Error Handling

**Common Issues:**
- Invalid JSON format
- Missing required fields
- Malformed URL structure
- Invalid variable references
- Unsupported authentication type
- Unsupported body mode

**Error Handling Strategy:**
- Validate JSON structure early
- Provide clear error messages
- Skip invalid requests (with warning)
- Continue parsing other requests
- Log all errors for debugging

---

## 14. Complete Example

### 14.1 Full Collection Example

```json
{
  "info": {
    "_postman_id": "12345678-1234-1234-1234-123456789abc",
    "name": "Example API Collection",
    "description": "Complete example collection",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "auth": {
    "type": "bearer",
    "bearer": [
      {
        "key": "token",
        "value": "{{auth_token}}",
        "type": "string"
      }
    ]
  },
  "variable": [
    {
      "key": "base_url",
      "value": "https://api.example.com",
      "type": "string"
    },
    {
      "key": "auth_token",
      "value": "",
      "type": "string"
    }
  ],
  "item": [
    {
      "name": "Authentication",
      "item": [
        {
          "name": "Login",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"email\": \"{{$randomEmail}}\",\n  \"password\": \"password123\"\n}",
              "options": {
                "raw": {
                  "language": "json"
                }
              }
            },
            "url": {
              "raw": "{{base_url}}/auth/login",
              "host": ["{{base_url}}"],
              "path": ["auth", "login"]
            }
          }
        }
      ]
    },
    {
      "name": "Get User",
      "request": {
        "method": "GET",
        "header": [
          {
            "key": "Accept",
            "value": "application/json"
          }
        ],
        "url": {
          "raw": "{{base_url}}/users/{{user_id}}?include=profile",
          "host": ["{{base_url}}"],
          "path": ["users", "{{user_id}}"],
          "query": [
            {
              "key": "include",
              "value": "profile"
            }
          ]
        }
      }
    }
  ]
}
```

---

## 15. Implementation Checklist

When implementing the parser, ensure you handle:

- [ ] Collection metadata (info object)
- [ ] Collection-level variables
- [ ] Collection-level authentication
- [ ] Nested folder structure (recursive parsing)
- [ ] All HTTP methods
- [ ] URL components (raw, structured, path, query)
- [ ] Headers (with variables)
- [ ] All body modes (raw, formdata, urlencoded, file, graphql)
- [ ] Request-level authentication (overrides collection)
- [ ] Request-level variables
- [ ] Variable resolution (all scopes)
- [ ] Dynamic variables (Postman built-in)
- [ ] Path variables
- [ ] Query parameters (enabled/disabled)
- [ ] Response examples (optional)
- [ ] Both schema versions (v2.0 and v2.1.0)
- [ ] Error handling and validation

---

## Resources

- **Postman Collection Schema v2.1.0**: https://schema.getpostman.com/json/collection/v2.1.0/docs/index.html
- **Postman Collection Schema v2.0**: https://schema.getpostman.com/json/collection/v2.0.0/docs/index.html
- **Postman Dynamic Variables**: https://learning.postman.com/docs/writing-scripts/script-references/variables-list/

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Purpose**: Complete guide for parsing and understanding Postman JSON collections
