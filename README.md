<h1 align="center">openapi.mq</h1>

An [OpenAPI 3.x](https://spec.openapis.org/oas/v3.1.0) specification utility module implemented for [mq](https://github.com/harehare/mq).

## Features

- Parse OpenAPI YAML or JSON specification files
- Inspect paths, operations, parameters, and response codes
- Extract schemas and security schemes from components
- Filter operations by tag
- Render API summaries as Markdown tables

## Installation

Copy `openapi.mq` to your mq module directory, or reference it with `-L`.

```sh
cp openapi.mq ~/.local/mq/config/
```

### HTTP Import (no local installation needed)

HTTP imports are disabled by default; pass `--allow-http-import` to import directly from GitHub without any local setup:

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/openapi.mq" | openapi::openapi_parse(.) | openapi::openapi_path_names(.)' openapi.yaml
```

Pin to a specific release with `@vX.Y.Z`:

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/openapi.mq@v0.1.0" | openapi::openapi_parse(.) | openapi::openapi_path_names(.)' openapi.yaml
```

## Usage

```sh
mq -L /path/to/modules -I raw \
  'import "openapi" | openapi::openapi_parse(.) | openapi::openapi_path_names(.)' openapi.yaml
```

## API

### Parsing

#### `openapi_parse(input)`

Parses an OpenAPI YAML or JSON string and returns the parsed structure.

### Metadata

| Function | Description |
|---|---|
| `openapi_version(spec)` | OpenAPI version string (e.g. `"3.1.0"`) |
| `openapi_info(spec)` | Info object |
| `openapi_title(spec)` | API title from info |
| `openapi_api_version(spec)` | API version string from info |
| `openapi_servers(spec)` | Servers array |
| `openapi_tags(spec)` | Global tags array |

### Paths & Operations

| Function | Description |
|---|---|
| `openapi_paths(spec)` | Paths object as a dict |
| `openapi_path_names(spec)` | Array of path strings |
| `openapi_operations(spec)` | All operations as `{path, method, operation}` dicts |
| `openapi_operations_by_tag(spec, tag)` | Operations filtered by tag name |
| `openapi_parameters(operation)` | Parameters array from an operation |
| `openapi_response_codes(operation)` | Response status code strings |
| `openapi_request_body(operation)` | Request body object, or None |

### Components

| Function | Description |
|---|---|
| `openapi_schemas(spec)` | Schemas dict from `components.schemas` |
| `openapi_security_schemes(spec)` | Security schemes from `components.securitySchemes` |

### Rendering

| Function | Description |
|---|---|
| `openapi_to_markdown_table(spec)` | Markdown table of paths, methods, and summaries |

## Example

Given `openapi.yaml`:

```yaml
openapi: 3.1.0
info:
  title: Pet Store
  version: 1.0.0
paths:
  /pets:
    get:
      summary: List all pets
      tags: [pets]
      responses:
        200:
          description: A list of pets
```

```sh
# List all path names
mq -L . -I raw 'import "openapi" | openapi::openapi_parse(.) | openapi::openapi_path_names(.)' openapi.yaml
# => ["/pets"]

# Get all operations
mq -L . -I raw 'import "openapi" | openapi::openapi_parse(.) | openapi::openapi_operations(.)' openapi.yaml

# Render a Markdown summary table
mq -L . -I raw 'import "openapi" | openapi::openapi_parse(.) | openapi::openapi_to_markdown_table(.)' openapi.yaml
```

## License

MIT
