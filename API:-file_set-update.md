## API: file_set update (WIP)

### Request URI

    PATCH /api/file_sets/<file_set UUID>

## Parameters

The following params are accepted:

- `file_set[files][]` (bitstream): Content of file_set's binary instance.

### Response Code
The update request was successful:

    200 Accepted

### Request Example

The following request, using cURL, updates an existing file_set's binary.
```
curl -i -u citi:password -X PATCH\
 -F 'file_set[files][]=@spec/fixtures/sun.png'\
 http://localhost:3000/api/file_sets/4f622807-720c-4f88-a047-eb0eb55ee375
```