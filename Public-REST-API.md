The public REST API offers a discrete web root, `/pub_api`. 

## Thumbnails

### Request

```
GET /pub_api/assets/<asset_uuid>/thumbnail
```

Where `<asset_uuid>` is the [RFC4122](https://www.ietf.org/rfc/rfc4122.txt)-like identifier of the asset. 

### Response

```
200 OK
```

A pre-sized thumbnail of the intermediate file is returned on a successful request.

[TODO add 404 and other possible error codes]