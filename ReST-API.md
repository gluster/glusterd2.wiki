## Overview
The main communication interface with GlusterD-2.0 (GD2) will be a HTTP ReST interface. This interface will be made use of by the GD2 CLI, and will also be available for external consumers to use.

GD2 will provide ReST interfaces for the management of peers, management of volumes, local-GlusterD management, interfaces for monitoring (events) and long-running asynchronous operations.

## Authentication
The API will use a stateless authentication model using JSON web tokens. This will be based on the [Heketi authentication model][1].
> This is still tentative

## API
GD2 uses JSON as its data serialization format. XML support is not planned initially.

Most APIs use use the following methods on the URIs:

URIs in the form of `/<ReST endpoint>/{id}`
Responses and requests are in JSON format
POST: Send data to GD2 where the body has data described in JSON format.
GET: Retrieve data from GD2 where the body has data described in JSON format.
DELETE: Deletes the specified object from GD2.

The HTTP content-type for all requests and responses will be `application/json`.

### Peers
The _peers_ endpoint will be used to manage peers in the cluster. All _peers_ endpoints will have the prefix `/peers/`.

#### Attach peer
- **Method** : `POST`
- **Endpoint** : `/peers/`
- **Status code**: `201`
- **Parameters** :  None
- **Request body**:
	- *addresses* : An array of strings. Gives a list of addresses by which the new host can be contacted. The addresses can be FQDNs, short-names or IP addresses. At least 1 address is required
	- *name* : A string, optional. The name to be used for the peer. This name can be used to refer to the peer in other commands. If not given, the first address in the addresses array will be used as the name.
	- Example : 
```json
{
    "addresses": [
        "host1name1",
        "host1name2"
    ],
    "name": "host1"
}
```
- **Response body**:
	- *id* : A string. The UUID of the newly added peer
	- Example :
```json
	{ "id" : "de305d54-75b4-431b-adb2-eb6b9e546014"}
```

#### Get peer
- **Method** : `GET`
- **Endpoint** : `/peers/{id}`
- **Status code** : `200`
- **Parameters** :
	- `id` : UUID of the peer or the name of the peer to get.
- **Request body** : *Empty*
- **Response body** :
	- *id* : A string. The UUID of the peer
	- *name* : A string. The name of the peer.
	- *addresses* : An array of strings. Each entry in the list is an address by which the peer can be connected to.
	- *online* : A boolean. Gives online status of the peer
	- Example :
```json
{
    "id": "c1cf34e2-5bb7-4885-b8c2-0d92199993f9",
    "name": "peer2",
    "addresses": [
      "p2a1",
      "p2a2",
      "p2a3"
    ],
    "online": true
}
```

#### List peers
- **Method** : `GET`
- **Endpoint** : `/peers/`
- **Status code** : `200`
- **Parameters** : *None*
- **Request body** : *Empty*
- **Response body** : An array of JSON objects of a peer. For details of each object refer *Get peer*.

#### Detach peer
- **Method** : `DELETE`
- **Endpoint**: `/peers/{id}`
- **Status code** : `204`
- **Parameters** :
	- `id` : Name or ID of peer to be detached from the cluster
- **Request body** : *Empty*
- **Response body** : *Empty*

### Volumes
The _volumes_ endpoints will be used to manage volumes in the cluster. All _volumes_ endpoints have the prefix `/volumes/`

#### Create volume
- **Method** : `POST`
- **Endpoint**: `/volumes/`
- **Status code** : `201`
- **Parameters** : *None*
- **Request body** :
- **Response body** :

#### Get volume
- **Method** : `GET`
- **Endpoint**: `/volumes/{id}`
- **Status code** : `201`
- **Parameters** :
	- `id` : Name or ID of volume
- **Request body** : *Empty*
- **Response body** :

#### Get volumes
- **Method** : `POST`
- **Endpoint**: `/volumes/`
- **Status code** : `201`
- **Parameters** : *None*
- **Request body** : *Empty*
- **Response body** :

#### Start volume
- **Method** : `POST`
- **Endpoint**: `/volumes/{id}/start`
- **Status code** : `200`
- **Parameters** :
	- `id`: Name or ID of volume
- **Request body** : *Empty*
- **Response body** :

#### Stop volume
- **Method** : `POST`
- **Endpoint**: `/volumes/{id}/stop`
- **Status code** : `200`
- **Parameters** :
	- `id` : Name or ID of volume
- **Request body** :
- **Response body** :

#### Delete volume
- **Method** : `DELETE`
- **Endpoint**: `/volumes/{id}`
- **Status code** : `204`
- **Parameters** :
	- Name or ID of volume
- **Request body** :
- **Response body** :

[1]: https://github.com/heketi/heketi/wiki/API#authentication