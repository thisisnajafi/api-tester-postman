# Quick Start Guide - Postman API Tester

This guide provides a condensed overview to get you started quickly. For detailed information, refer to `PROJECT_DOCUMENTATION.md`.

## 🎯 Project Goal

Build a Python desktop application using Qt that:
- Loads Postman JSON collection files
- Tests all API routes automatically
- Generates comprehensive test reports
- Handles dynamic fields and variables
- Supports all Postman JSON formats

## 🛠️ Tech Stack

```
Python 3.9+
├── PySide6 (Qt UI framework)
├── requests (HTTP client)
├── jsonschema (JSON validation)
├── reportlab (PDF reports)
├── openpyxl (Excel reports)
└── python-dotenv (Configuration)
```

## 📁 Project Structure (Simplified)

```
postman-api-tester/
├── src/
│   ├── main.py              # Entry point
│   ├── models/              # Data models
│   ├── parsers/             # Postman JSON parsers
│   ├── executors/           # HTTP request executors
│   ├── ui/                  # Qt UI components
│   ├── reports/             # Report generators
│   └── utils/               # Utilities
├── tests/                   # Test files
└── requirements.txt
```

## 🚀 Getting Started (5 Steps)

### Step 1: Setup Environment
```bash
# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# or
source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install PySide6 requests jsonschema reportlab openpyxl python-dotenv
```

### Step 2: Create Basic Structure
```bash
mkdir -p src/{models,parsers,executors,ui,reports,utils}
touch src/__init__.py src/main.py
```

### Step 3: Start with Parser
Create `src/parsers/postman_parser.py`:
- Parse Postman JSON
- Extract requests recursively
- Handle variables

### Step 4: Create Executor
Create `src/executors/request_executor.py`:
- Execute HTTP requests
- Handle responses
- Manage errors

### Step 5: Build UI
Create `src/ui/main_window.py`:
- Load collection file
- Display requests
- Execute tests
- Show results

## 📋 Core Components

### 1. Postman Parser
**Purpose**: Parse Postman JSON and extract all requests

**Key Features**:
- Support v2.0 and v2.1.0 schemas
- Handle nested folders (recursive)
- Extract variables
- Parse authentication

**Example**:
```python
parser = PostmanParser()
collection = parser.parse(json_file)
requests = collection.get_all_requests()
```

### 2. Request Executor
**Purpose**: Execute HTTP requests and capture responses

**Key Features**:
- Support all HTTP methods
- Handle all body types
- Manage authentication
- Error handling

**Example**:
```python
executor = RequestExecutor()
response = executor.execute(request)
```

### 3. Variable Resolver
**Purpose**: Resolve variables in URLs, headers, and body

**Priority Order**:
1. Local variables (request-level)
2. Environment variables
3. Collection variables

**Example**:
```python
resolver = VariableResolver(collection_vars, env_vars)
resolved_url = resolver.resolve_url("{{base_url}}/users")
```

### 4. Report Generator
**Purpose**: Generate test reports in multiple formats

**Formats**:
- HTML (with styling)
- PDF (professional layout)
- Excel (with sheets)

**Example**:
```python
generator = ReportGenerator(results)
generator.generate_html("report.html")
```

## 🎨 UI Layout

```
┌─────────────────────────────────────────┐
│  Menu Bar                               │
├─────────────────────────────────────────┤
│  Toolbar [Load] [Run] [Stop] [Report]   │
├──────────────┬──────────────────────────┤
│              │                          │
│  Request     │  Request Editor /       │
│  List        │  Response Viewer        │
│  (Tree)      │                          │
│              │                          │
├──────────────┴──────────────────────────┤
│  Status Bar                              │
└─────────────────────────────────────────┘
```

## 🔑 Key Algorithms

### Recursive Request Extraction
```python
def extract_requests(items):
    requests = []
    for item in items:
        if 'request' in item:
            requests.append(parse_request(item))
        elif 'item' in item:
            requests.extend(extract_requests(item['item']))
    return requests
```

### Variable Resolution
```python
def resolve(text, variables):
    for var_name, var_value in variables.items():
        text = text.replace(f"{{{{{var_name}}}}}", var_value)
    return text
```

## 📊 Report Structure

### Summary Section
- Total requests: X
- Passed: Y
- Failed: Z
- Success rate: %
- Total time: Xs

### Details Section
For each request:
- Name, Method, URL
- Status code, Response time
- Request headers & body
- Response headers & body
- Error (if failed)

## 🧪 Testing Strategy

1. **Unit Tests**: Test each component independently
2. **Integration Tests**: Test full workflow
3. **UI Tests**: Test user interactions
4. **Sample Collections**: Test with provided Postman files

## 🐛 Common Issues

| Issue | Solution |
|-------|----------|
| Nested folders not parsed | Use recursive function |
| Variables not resolved | Check priority order |
| Auth not working | Verify auth type support |
| Slow with large collections | Use async execution |

## 📝 Development Phases

1. **Week 1-2**: Foundation (setup, models, basic parser)
2. **Week 3-4**: Core (executor, UI, basic reports)
3. **Week 5-6**: Advanced (dynamic fields, async, polish)
4. **Week 7-8**: Testing & bug fixes
5. **Week 9**: Deployment

## 🎯 Success Criteria

- ✅ Parse all sample Postman collections
- ✅ Execute all requests successfully
- ✅ Generate comprehensive reports
- ✅ Handle variables correctly
- ✅ User-friendly interface

## 📚 Next Steps

1. Read `PROJECT_DOCUMENTATION.md` for details
2. Use `IMPLEMENTATION_CHECKLIST.md` to track progress
3. Start with Phase 1: Foundation
4. Test with provided sample collections
5. Iterate and improve

## 💡 Pro Tips

- Start simple: Get basic parsing working first
- Test incrementally: Test each component as you build
- Use sample collections: Test with real Postman exports
- Handle errors gracefully: Show clear error messages
- Document as you go: Add docstrings and comments

## 🔗 Key Resources

- Postman Schema: https://schema.getpostman.com/json/collection/v2.1.0/
- PySide6 Docs: https://doc.qt.io/qtforpython/
- Requests Docs: https://requests.readthedocs.io/

---

**Ready to start?** Begin with Phase 1 in the checklist! 🚀
