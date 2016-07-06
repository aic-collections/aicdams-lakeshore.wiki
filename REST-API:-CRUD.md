## Create Individual Asset

### Request URI
    POST <API endpoint root>/<model>

`<model>` is a string whose value corresponds to the Sufia model to be created, e.g. `StillImage`. 

### Request Body Parameters

Parameters not defined in the following list will be ignored. 

- `metadata` (JSON object): Asset metadata. Property names follow the LAKEshore field names. Property values are enclosed in lists, regardless of whether they are single- or multi-valued. 
- `content[<name>]` (bitstream | URL): Content of asset instance. The variable name is the name of the instance. If the value is a URL, the resource is fetched and ingested in the repository. The original file is mandatory. *In the first release, only directly uploaded bitstreams are supported.*
- `ref_content[<name>]` (URL): URL of externally referenced asset instance. The content will NOT be ingested but rather referenced in the repository. *This feature is not supported in the first release.*
- `visibility` (string): either `institution` or `department`. This implies that the client is authenticated as a user (delegation), e.g. via SSO. 
- `sharing` (JSON object): user- and group-level permissions. See example below. 

`<name>`: designates a particular role for each file. `original`, `pres_master` and `intermediate` are supported. Alternatively, numeric values indicate additional instances with no defined role. At least one file with the original role should be present. 

If `intermediate` is not present, the original file is additionally assigned this role by LAKEshore. 

### Response Code

    202 Accepted

This means that the creation job has started, not that the asset has been successfully created. If the creation, which is asynchronous, fails, an error will be logged.

    400 Bad Request

If some mandatory metadata are missing, metadata validation fails or any other exception is raised by Sufia. 

### Response Headers

`Location`: URI of new resource in LAKEshore. 

### Request Example

The following request, using `curl`, creates an asset with four instances: original, intermediate, preservation master and a one-off derivative with no role. The resource is only visible by the user's department. User jdoe99 is able to view and modify the resource, IS department (ID #112) can view the resource. 

    curl -X POST \
    -F 'metadata={"legacy_uid": ["G253234","another_ID_from some_other_app"], "citi_uid": ["12324"]}' \
    -F 'content[original]=@img1_original.dng' \
    -F 'content[pres_master]=@img1_pres.tiff' \
    -F 'content[intermediate]=@img1_intermediate.tiff' \
    -F 'content[0]=@img1_oddball_deriv.jpg' \
    -F 'visibility=department' \
    -F 'sharing={"user" : {"jdoe99" : "write"}, "group" : {"112" : "read"}}' \
    \
    'https://lakeshore.artic.edu/api/StillImage' 

