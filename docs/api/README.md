# API Documentation

This project currently contains no source code files exporting public APIs. When APIs are added, document them here in the following structure:

## Module: <module or package name>
- Description: <what the module does>

### Function: <functionName>(<params>): <return type>
- Summary: <1-2 lines>
- Parameters:
  - `<name>` (<type>): <description>
- Returns: <type> — <description>
- Throws: <errors/exceptions>
- Example:
```ts
const result = await functionName(arg1, { option: true });
console.log(result);
```

### Class: <ClassName>
- Summary: <1-2 lines>
- Constructor: `new ClassName(<params>)`
- Methods:
  - `<methodName>(<params>): <return type>` — <description>
- Example:
```ts
const client = new ClassName(config)
await client.doThing()
```

### REST Endpoint: `GET /v1/resource`
- Summary: <what it does>
- Query params: `<name>` — <description>
- Response: `<schema or example>`
- Example:
```bash
curl -sS "https://api.example.com/v1/resource?name=value"
```
