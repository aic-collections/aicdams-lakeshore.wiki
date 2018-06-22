### Request URI

    PUT /api/file_sets/<file_set UUID>

## Parameter(s)

The following is **required**:

- `[depositor]` (string): This is the `nick` of the `AICUser`, in LAKE, that you would like the depositor of the file_set, set to.
- `file_set[files][]` (bitstream): Content of file_set's binary file. Only accepts one file but array / indexed list is required.

### Response Code
The update request was successful:

    200 OK

### Request Example

The following request, using cURL, updates an existing file_set's binary.
```
curl -i -u citi:password -X PUT\
 -F 'depositor=laketest'\
 -F 'file_set[files][]=@spec/fixtures/sun.png'\
 http://localhost:3000/api/file_sets/4f622807-720c-4f88-a047-eb0eb55ee375
```