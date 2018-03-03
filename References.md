To use references, there are three options, local references, external references to a specific value, and external references to a whole file. The syntax for each is below.

### Local Reference

Input
```json
{
    "a": "b",
    "c": { "$ref": "#/a" }
}
```

Output
```json
{
    "a": "b",
    "c": "b"
}
```