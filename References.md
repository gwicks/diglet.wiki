To use references, there are three options, local references, external references to a specific value, and external references to a whole file. Refer to the testing directory for more examples. The syntax for each is below.

## Local Reference

Simply replaces the value relative to the root of the object.

input.json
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

## External References

### Single Object
input.json
```json
{
    "foo": { "$ref": "./bar.json#/baz" },
    "far": "test"
}
```

bar.json
```json
{
    "baz": "bar",
    "c": "d"
}
```

Output
```json
{
   "foo": "bar",
   "far": "test"
}
```
### Full File
input.json
```json
{
    "foo": { "$ref": "./bar.json" },
    "far": "test"
}
```

bar.json
```json
{
    "baz": "bar",
    "c": "d"
}
```

Output
```json
{
   "foo": {
      "baz": "bar",
      "c": "d"
   },
   "far": "test"
}
```