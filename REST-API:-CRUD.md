### Create Asset
#### Request
    POST <API endpoint root>/<asset type URI>
#### Request Parameters
- `properties` (*JSON object*): properties to be set for the object. Property URIs can be namespace-prefixed according to prefixes set in repository. Property values are enclosed in lists, regardless of whether they are single- or multi-valued. 
- `*` (*bitstream | URL*): Content of asset instance. The variable name is the type of the instance. If the value is a URL, the resource is fetched and ingested in the repository. 
- `ref_*` (*URL*): URL of externally referenced asset instance. The content will NOT be ingested but rather referenced in the repository.

**Note on `aic:legacyUid`**: This property is unique within the same asset types. If an asset of the same type already exists in the repo with a `aic:legacyUid` property that is the same as the one being created, a `409 Conflict` error is returned because the asset is considered a duplicate. You have to use `PUT` or `PATCH` to update an existing asset.
#### Response Code
    201 Created
On successful creation.

    409 Conflict
If another resource exists with the same `aic:legacyUid` value.

#### Response Headers
- `Location` (*URI*): URI of new resource

#### Request Example
    curl -u 'user:password' -X POST -F \
    'props={"aic:legacyUid": ["G253234","another_ID_from some_other_app"], "aic:citiObjPkey": ["12324", "67344"], "aic:citiPrefObjPkey": ["45223"]}' \
    -F 'aic:OriginalInstance=@/img1.tif;type=image/tiff' -F 'aic:OtherInstance=@img1.jpg;type=image/jpeg' \
    'http://lakeshore.myrepo.edu/aictype:Image'
### Retrieve Individual Resource
#### Request
    GET <API endpoint root>
#### Request Parameters
- `uid_uri` (*URI*): URI of property to use as unique identifier. E.g. "aic:uid" or "aic:legacyUid".
- `uid_value` (*string*): UID to search for. 

#### Request Headers
- `Accept`: Specify output format. Currently "application/json", "text/turtle" and "text/csv" are accepted.

#### Response Code
    200 OK
If resource is found.

    404 Not Found
If no resource is found with given UID.

    400 Bad Request
If the UID URI is not valid or the request is otherwise malformed.
#### Response Headers
- `Location` (*URI*): URI of resource in LAKE. 

#### Request Example
    curl -u 'user:password' -H 'Accept:text/turtle,*/*;q=0.5' \
    'http://lakeshore.myrepo.edu/?uid_uri=aic:uid&uid_value=SI-3487235'
#### Response Example
\<resource triples as from fcrepo or binary stream\>
### Update Resource
@TODO
### Delete Resource
@TODO