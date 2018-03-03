To use references, there are three options, local references, external references to a specific value, and external references to a whole file. Refer to the testing directory for more examples. The syntax for each is below.

### Local Reference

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

### External References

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
    "baz": "bar"
}
```

Output
```json
{
   "foo": "bar",
   "far": "test"
}
```