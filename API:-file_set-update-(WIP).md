## API: file_set update (WIP)

### Request URI

    PATCH /api/file_sets/<file_set UUID>

## Parameters

The following params are accepted:

- `file_set[files][]` (file): Depositor nick. This is the user on behalf of whom the files are created or updated. 

### Response Code
The update job has been acknowledged:

    200 Accepted
