# WordPress MCP Server: Developer Guide

This guide covers advanced topics, implementation details, and best practices for developers extending or maintaining the WordPress MCP Server.

---

## Table of Contents

- [Architecture](#architecture)
- [Development Setup](#development-setup)
- [Adding New Tools](#adding-new-tools)
- [Authentication](#authentication)
- [Request Handling](#request-handling)
- [Error Handling](#error-handling)
- [Testing](#testing)
- [Deployment](#deployment)
- [Performance Optimization](#performance-optimization)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)

---

## Architecture

### Technology Stack

```
┌─────────────────────────────────────────────────────┐
│                   FastMCP Server                    │
│  (MCP Protocol Implementation + HTTP Transport)     │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│              WordPress MCP Tools Layer              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │ Posts   │ │ Pages   │ │ Categories │ │  Tags  │  │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘  │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│               HTTPX Async Client                    │
│              (HTTP Request Layer)                   │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│            WordPress REST API (v2)                  │
│        /wp/v2/posts | /wp/v2/pages | ...           │
└─────────────────────────────────────────────────────┘
```

### Key Components

1. **FastMCP Server**: Handles MCP protocol, tool registration, and HTTP transport
2. **Tool Functions**: Decorated async functions that implement WordPress operations
3. **HTTPX Client**: Async HTTP client for WordPress API communication
4. **Authentication Layer**: Basic auth using Application Passwords
5. **Logging System**: Request/response logging for debugging

---

## Development Setup

### Prerequisites

- Python 3.10+
- Docker (for containerized development)
- WordPress site with REST API access

### Local Development

```bash
# Clone repository
git clone https://github.com/sadaigm/wp-mcp.git
cd wp-mcp

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
.\venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Install in development mode
pip install -e .

# Configure environment
cp .env.example .env
# Edit .env with your credentials

# Run server
python wordpress_server.py
```

### Docker Development

```bash
# Build image
docker build -t wp-mcp:dev .

# Run with volume mounting for live reload
docker run --rm -it \
  -p 8000:8000 \
  --env-file .env \
  -v $(pwd):/app \
  wp-mcp:dev

# Or use docker-compose
docker-compose up --build
```

### Development Dependencies

For testing and development, add to `requirements-dev.txt`:

```txt
pytest>=7.4.0
pytest-asyncio>=0.21.0
pytest-cov>=4.1.0
black>=23.7.0
ruff>=0.0.280
mypy>=1.5.0
```

---

## Adding New Tools

### Tool Template

```python
@mcp.tool()
async def my_new_tool(
    required_param: str,
    optional_param: int = 10,
    flags: bool = False
) -> Dict[str, Any]:
    """
    Brief description of what the tool does.

    Args:
        required_param: Description of required parameter
        optional_param: Description of optional parameter
        flags: Description of boolean flag

    Returns:
        Dictionary with result or error

    Example:
        result = await my_new_tool(
            required_param="value",
            optional_param=20
        )
    """
    try:
        # Implementation
        data = {"param": required_param}
        result = await make_request("POST", "endpoint", data=data)
        return result
    except Exception as e:
        logger.error(f"Tool failed: {e}")
        return {
            "error": True,
            "message": str(e)
        }
```

### Tool Naming Conventions

| Pattern | Usage | Example |
|---------|-------|---------|
| `list_*` | Get multiple items | `list_posts` |
| `get_*` | Get single item | `get_post` |
| `create_*` | Create new item | `create_post` |
| `update_*` | Modify existing | `update_post` |
| `delete_*` | Remove item | `delete_post` |
| `publish_*` | Change to publish | `publish_post` |
| `bulk_*` | Multiple operations | `publish_bulk_posts` |
| `all_*` | All items | `publish_all_drafts` |

### Parameter Best Practices

1. **Use type hints** for all parameters
2. **Provide defaults** for optional parameters
3. **Document constraints** in docstring
4. **Validate input** before API calls
5. **Limit lists** to reasonable sizes

```python
# Good
async def create_post(
    title: str,
    content: str,
    status: str = "draft",  # Default value
    categories: Optional[List[int]] = None,  # Optional with type
    tags: Optional[List[int]] = None
) -> Dict[str, Any]:
    """Create a new WordPress post.

    Args:
        title: Post title (max 200 chars)
        content: HTML content
        status: One of: publish, draft, pending, private
        categories: List of category IDs (max 10)
        tags: List of tag IDs (max 20)
    """
    # Validate
    if len(title) > 200:
        return {"error": True, "message": "Title too long"}
    if status not in ["publish", "draft", "pending", "private"]:
        return {"error": True, "message": "Invalid status"}
    if categories and len(categories) > 10:
        return {"error": True, "message": "Too many categories"}

    # Implementation...
```

---

## Authentication

### Application Passwords

WordPress uses Application Passwords for REST API authentication:

1. **Generate in WordPress Admin:**
   - Users > Profile > Application Passwords
   - Name: "MCP Server"
   - Copy generated password

2. **Store securely:**
   ```bash
   # .env file (never commit)
   WP_APP_PASSWORD=abcd-efgh-ijkl-mnop-1234-5678
   ```

3. **Never log passwords:**
   ```python
   def get_auth_headers() -> Dict[str, str]:
       credentials = base64.b64encode(
           f"{WP_USERNAME}:{WP_APP_PASSWORD}".encode()
       ).decode()
       return {
           "Authorization": f"Basic {credentials}",
           "Content-Type": "application/json"
       }
   ```

### Authentication in Requests

```python
async def make_request(
    method: str,
    endpoint: str,
    data: Optional[Dict] = None,
    params: Optional[Dict] = None
) -> Dict[str, Any]:
    # Only add auth for write operations
    headers = {}
    if method in ["POST", "PUT", "DELETE"]:
        headers = get_auth_headers()

    # Make request...
```

---

## Request Handling

### The make_request Function

Centralized request handling provides:

1. **Consistent error handling**
2. **Logging of all requests/responses**
3. **Timeout management**
4. **Status code handling**

```python
async def make_request(
    method: str,
    endpoint: str,
    data: Optional[Dict] = None,
    params: Optional[Dict] = None
) -> Dict[str, Any]:
    """Make HTTP request to WordPress API."""
    url = get_api_url(endpoint)
    headers = get_auth_headers() if method in ["POST", "PUT", "DELETE"] else {}

    # Log request
    logger.info(f"REST Request: {method} {url}")

    async with httpx.AsyncClient() as client:
        try:
            # Make request with timeout
            if method == "GET":
                response = await client.get(
                    url, headers=headers, params=params, timeout=30.0
                )
            elif method == "POST":
                response = await client.post(
                    url, headers=headers, json=data, params=params, timeout=30.0
                )
            # ... other methods

            # Log response
            logger.info(f"Response Status: {response.status_code}")

            # Handle errors
            response.raise_for_status()
            return response.json()

        except httpx.HTTPStatusError as e:
            logger.error(f"HTTP Status Error: {e.response.status_code}")
            return {
                "error": True,
                "status_code": e.response.status_code,
                "message": e.response.text
            }
        except httpx.RequestError as e:
            logger.error(f"Request Error: {str(e)}")
            return {
                "error": True,
                "message": f"Request failed: {str(e)}"
            }
```

### Request Patterns

**Simple GET:**
```python
async def list_items():
    return await make_request("GET", "posts")
```

**GET with parameters:**
```python
async def search_posts(query: str):
    return await make_request(
        "GET",
        "posts",
        params={"search": query, "per_page": 10}
    )
```

**POST with data:**
```python
async def create_item(title: str, content: str):
    return await make_request(
        "POST",
        "posts",
        data={"title": title, "content": content, "status": "draft"}
    )
```

**UPDATE (POST to specific ID):**
```python
async def update_item(item_id: int, title: str):
    return await make_request(
        "POST",
        f"posts/{item_id}",
        data={"title": title}
    )
```

**DELETE:**
```python
async def delete_item(item_id: int, force: bool = False):
    return await make_request(
        "DELETE",
        f"posts/{item_id}",
        params={"force": "true" if force else "false"}
    )
```

---

## Error Handling

### Error Response Format

All errors follow this structure:

```python
{
    "error": True,
    "status_code": int,  # For HTTP errors
    "message": str       # Human-readable error
}
```

### HTTP Status Code Handling

| Status | Meaning | Common Causes |
|--------|---------|---------------|
| 200 | Success | Request completed |
| 201 | Created | Resource created |
| 400 | Bad Request | Invalid parameters |
| 401 | Unauthorized | Invalid credentials |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | WordPress server issue |

### Error Handling Pattern

```python
async def safe_tool_call(
    post_id: int,
    title: str
) -> Dict[str, Any]:
    """Tool with comprehensive error handling."""
    # Validate input
    if not title or not title.strip():
        return {
            "error": True,
            "message": "Title cannot be empty"
        }

    # Make request
    result = await update_post(post_id=post_id, title=title)

    # Handle errors
    if result.get("error"):
        status = result.get("status_code")
        if status == 404:
            return {"error": True, "message": "Post not found"}
        elif status == 403:
            return {"error": True, "message": "Permission denied"}
        else:
            return result

    # Success
    return result
```

---

## Testing

### Unit Testing with Pytest

```python
# tests/test_tools.py
import pytest
from wordpress_server import create_post, update_post

@pytest.mark.asyncio
async def test_create_post():
    """Test post creation."""
    result = await create_post(
        title="Test Post",
        content="Test content",
        status="draft"
    )

    assert "error" not in result
    assert result["title"]["rendered"] == "Test Post"
    assert result["status"] == "draft"

@pytest.mark.asyncio
async def test_create_post_validation():
    """Test post validation."""
    result = await create_post(
        title="",  # Empty title
        content="Content"
    )

    assert result.get("error") == True
```

### Integration Testing

```python
# tests/integration/test_wordpress_api.py
import pytest
from wordpress_server import make_request

@pytest.mark.asyncio
async def test_wordpress_connection():
    """Test WordPress API connectivity."""
    result = await make_request("GET", "posts")
    assert isinstance(result, list)

@pytest.mark.asyncio
async def test_authentication():
    """Test authentication works."""
    result = await make_request(
        "POST",
        "posts",
        data={"title": "Auth Test", "content": "Testing"}
    )
    # Should succeed with valid auth
    assert "error" not in result or result.get("status_code") != 401
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=wordpress_server --cov-report=html

# Run specific test
pytest tests/test_tools.py::test_create_post

# Run async tests
pytest -m asyncio
```

---

## Deployment

### Production Deployment

1. **Environment Configuration:**
   ```bash
   # .env (production)
   WP_URL=https://yoursite.com
   WP_USERNAME=api_user
   WP_APP_PASSWORD=secure-password-here
   ```

2. **Docker Deployment:**
   ```bash
   # Build production image
   docker build -t wp-mcp:latest .

   # Run with restart policy
   docker run -d \
     --name wp-mcp \
     --restart unless-stopped \
     -p 8000:8000 \
     --env-file .env \
     wp-mcp:latest
   ```

3. **Docker Compose:**
   ```yaml
   # docker-compose.yml
   version: '3.8'
   services:
     wp-mcp:
       image: wp-mcp:latest
       container_name: wp-mcp
       restart: unless-stopped
       ports:
         - "8000:8000"
       env_file:
         - .env
       healthcheck:
         test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
         interval: 30s
         timeout: 10s
         retries: 3
   ```

### Health Checks

```python
# Add to wordpress_server.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
async def health_check():
    """Health check endpoint."""
    try:
        # Test WordPress connection
        await make_request("GET", "posts")
        return {"status": "healthy", "wordpress": "connected"}
    except Exception:
        return {"status": "unhealthy", "wordpress": "disconnected"}
```

### Monitoring

```python
# Add structured logging
import structlog

logger = structlog.get_logger()

# In tools
logger.info("post_created", post_id=result["id"], title=result["title"])
logger.error("post_creation_failed", error=str(e))
```

---

## Performance Optimization

### Connection Pooling

```python
# Reuse HTTP client
class WordPressClient:
    def __init__(self):
        self.client = httpx.AsyncClient(
            timeout=30.0,
            limits=httpx.Limits(max_connections=100, max_keepalive_connections=20)
        )

    async def close(self):
        await self.client.aclose()

# Global client
wp_client = WordPressClient()
```

### Caching

```python
from functools import lru_cache
from datetime import datetime, timedelta

class Cache:
    def __init__(self, ttl: int = 300):
        self.cache = {}
        self.ttl = ttl

    async def get(self, key: str):
        if key in self.cache:
            data, timestamp = self.cache[key]
            if datetime.now() - timestamp < timedelta(seconds=self.ttl):
                return data
        return None

    async def set(self, key: str, value):
        self.cache[key] = (value, datetime.now())

cache = Cache(ttl=300)  # 5-minute cache

async def get_categories_cached():
    cached = await cache.get("categories")
    if cached:
        return cached

    result = await list_categories()
    await cache.set("categories", result)
    return result
```

### Batch Operations

```python
async def batch_operation(
    items: List[Dict],
    operation: callable,
    batch_size: int = 10
):
    """Process items in batches."""
    results = []

    for i in range(0, len(items), batch_size):
        batch = items[i:i + batch_size]
        batch_results = await asyncio.gather(
            *[operation(item) for item in batch],
            return_exceptions=True
        )
        results.extend(batch_results)

    return results
```

---

## Security Considerations

### Input Validation

```python
from html import escape

def sanitize_input(text: str) -> str:
    """Sanitize user input."""
    if not text:
        return ""
    # Escape HTML entities
    return escape(text.strip())

async def create_post(title: str, content: str):
    # Validate and sanitize
    title = sanitize_input(title)
    if not title:
        return {"error": True, "message": "Invalid title"}

    # Continue...
```

### Rate Limiting

```python
from asyncio import Semaphore
from time import time

class RateLimiter:
    def __init__(self, max_calls: int, period: float):
        self.max_calls = max_calls
        self.period = period
        self.calls = []
        self.semaphore = Semaphore(max_calls)

    async def acquire(self):
        now = time()
        # Remove old calls
        self.calls = [t for t in self.calls if now - t < self.period]

        if len(self.calls) >= self.max_calls:
            await asyncio.sleep(self.period - (now - self.calls[0]))

        self.calls.append(now)
        await self.semaphore.acquire()

limiter = RateLimiter(max_calls=100, period=60)  # 100 calls/minute

async def make_request(...):
    await limiter.acquire()
    # Make request...
```

### Secret Management

```bash
# Never commit secrets
# .gitignore
.env
.env.local
*.pem
*.key

# Use environment variables
WP_APP_PASSWORD=os.getenv("WP_APP_PASSWORD")
```

---

## Troubleshooting

### Common Issues

**401 Unauthorized:**
```bash
# Check credentials
echo $WP_USERNAME
echo $WP_APP_PASSWORD

# Regenerate Application Password in WordPress
# Verify .env file is loaded
```

**Connection Timeout:**
```python
# Increase timeout
async with httpx.AsyncClient(timeout=60.0) as client:
    # Make request...
```

**CORS Errors:**
```python
# Add CORS headers (if running web interface)
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Debug Logging

```python
# Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Or for specific module
logging.getLogger("httpx").setLevel(logging.DEBUG)
```

---

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for new functionality
4. Ensure all tests pass (`pytest`)
5. Format code (`black wordpress_server.py`)
6. Lint code (`ruff check wordpress_server.py`)
7. Submit pull request

### Code Style

- Use `black` for formatting
- Use `ruff` for linting
- Follow PEP 8 guidelines
- Add docstrings to all public functions
- Type hint all function parameters

---

For questions or issues, please visit our [GitHub repository](https://github.com/sadaigm/wp-mcp).

---

> **Note:** This document was generated by AI. AI can make mistakes. Please verify all information and report any inaccuracies found in the repository.
