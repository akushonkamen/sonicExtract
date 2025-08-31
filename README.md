# SonicExtract

[![PyPI version](https://badge.fury.io/py/sonicextract.svg)](https://badge.fury.io/py/sonicextract)
[![Python Support](https://img.shields.io/pypi/pyversions/sonicextract.svg)](https://pypi.org/project/sonicextract/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Tests](https://github.com/sonicextract/sonicextract/workflows/Tests/badge.svg)](https://github.com/sonicextract/sonicextract/actions)

SonicExtract is a lightweight, high-performance agentic tool for structured text extraction using Large Language Models (LLMs). Designed specifically for OpenAI Function Calling and AI agent integration.

## ✨ Features

- 🚀 **Lightning Fast**: Optimized for speed with <2s startup time
- 🎯 **OpenAI Function Calling**: Native support for OpenAI Function Calling
- 🔧 **Schema-Driven**: JSON Schema-based extraction definitions
- 🤖 **Multi-Provider**: Support for OpenAI, Anthropic, and more
- 📦 **Lightweight**: Minimal dependencies, <100MB memory footprint
- 🛡️ **Type Safe**: 100% type annotated with mypy support
- 🧪 **Well Tested**: >85% test coverage

## 🚀 Quick Start

### Installation

```bash
# Basic installation
pip install sonicextract

# With OpenAI support
pip install sonicextract[openai]

# With Anthropic support  
pip install sonicextract[anthropic]

# With all providers
pip install sonicextract[all]
```

### Basic Usage

```python
import sonicextract

# Define what to extract
extraction_schema = {
    "entities": [
        {"name": "person", "description": "Person names mentioned"},
        {"name": "organization", "description": "Company or organization names"},
        {"name": "location", "description": "Geographic locations"}
    ]
}

# Provide examples
examples = [
    {
        "input_text": "Apple CEO Tim Cook visited Microsoft headquarters in Seattle.",
        "expected_output": {
            "person": ["Tim Cook"],
            "organization": ["Apple", "Microsoft"],
            "location": ["Seattle"]
        }
    }
]

# Extract information
result = sonicextract.extract(
    text="Google's Sundar Pichai announced new AI features at the San Francisco conference.",
    extraction_schema=extraction_schema,
    examples=examples,
    provider="openai",
    model="gpt-4"
)

print(result.extractions)
# [
#   Extraction(entity_type='person', entity_value='Sundar Pichai'),
#   Extraction(entity_type='organization', entity_value='Google'),
#   Extraction(entity_type='location', entity_value='San Francisco')
# ]
```

### OpenAI Function Calling

```python
import openai
import sonicextract

# Get the tool schema
tools = [sonicextract.get_tool_schema()]

# Use with OpenAI
response = openai.chat.completions.create(
    model="gpt-4",
    messages=[
        {
            "role": "user", 
            "content": "Extract person names and companies from this news article: ..."
        }
    ],
    tools=tools,
    tool_choice="auto"
)

# Handle tool calls
if response.choices[0].message.tool_calls:
    tool_call = response.choices[0].message.tool_calls[0]
    if tool_call.function.name == "sonic_extract":
        # Process the extraction request
        result = sonicextract.handle_tool_call(tool_call.function.arguments)
        print(result)
```

## 📖 Documentation

### Core Concepts

#### Extraction Schema
Define what information to extract using JSON Schema:

```python
schema = {
    "entities": [
        {
            "name": "product",
            "description": "Product names or models",
            "required": True
        },
        {
            "name": "price", 
            "description": "Prices or costs mentioned",
            "required": False
        }
    ],
    "relationships": [
        {
            "from_entity": "product",
            "to_entity": "price",
            "relationship_type": "costs"
        }
    ]
}
```

#### Examples
Provide few-shot examples to guide extraction:

```python
examples = [
    {
        "input_text": "The iPhone 15 Pro costs $999",
        "expected_output": {
            "product": ["iPhone 15 Pro"],
            "price": ["$999"]
        }
    }
]
```

### Providers

#### OpenAI Provider
```python
result = sonicextract.extract(
    text="...",
    extraction_schema=schema,
    examples=examples,
    provider="openai",
    model="gpt-4",
    api_key="your-openai-key",
    temperature=0.1
)
```

#### Anthropic Provider
```python
result = sonicextract.extract(
    text="...",
    extraction_schema=schema,
    examples=examples,
    provider="anthropic", 
    model="claude-3-sonnet-20240229",
    api_key="your-anthropic-key"
)
```

### Configuration

Set API keys via environment variables:
```bash
export OPENAI_API_KEY="your-openai-key"
export ANTHROPIC_API_KEY="your-anthropic-key"
```

Or pass them directly:
```python
result = sonicextract.extract(
    text="...",
    # ... other params
    api_key="your-api-key"
)
```

## 🔧 Advanced Usage

### Custom Options
```python
result = sonicextract.extract(
    text="Long document text...",
    extraction_schema=schema,
    examples=examples,
    options={
        "provider": "openai",
        "model": "gpt-4",
        "temperature": 0.1,
        "max_tokens": 2000,
        "chunk_size": 3000  # For long documents
    }
)
```

### Error Handling
```python
try:
    result = sonicextract.extract(...)
    if result.success:
        print(f"Extracted {len(result.extractions)} entities")
    else:
        print(f"Extraction failed: {result.error}")
except sonicextract.ConfigurationError as e:
    print(f"Configuration error: {e}")
except sonicextract.ExtractionError as e:
    print(f"Extraction error: {e}")
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup

```bash
git clone https://github.com/sonicextract/sonicextract.git
cd sonicextract
pip install -e ".[dev]"
pre-commit install
```

### Running Tests

```bash
pytest
```

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

SonicExtract is inspired by and builds upon the excellent work of the [LangExtract](https://github.com/google/langextract) project by Google Research.
# sonicExtract
# sonicExtract
