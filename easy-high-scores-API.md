#### Table of Contents

* Get your private and public key
* RESTful API
* Status codes
* JSON Formatting
* Simple API

<br>

### Get your private and public key

Private keys are ```secrets.token_hex(32)```.

Public keys are a SHA256 hash (in hex form) of the private key.

Both are obtained via ```https://easyhighscores.com/new```

<br>

### RESTful API endpoint
 
```https://easyhighscores.com/api/<private key>```

POST/GET/DELETE.

<br>

### Status codes

```200 (Successful)``` Request successful.

```400 (Bad Request)``` Bad formatted JSON.

```401 (Unauthorized)``` Missing or incorrect private or public key.

<br>

### JSON Formatting

#### POST

Array of score objects.

[name] alphanumerical string, length 1-50 (required)

[score] alphanumerical string, length 1-50 (required)

```
    [
        {
            "name": "Alice",
            "score": "123"
        },
        {
            "name": "Bob",
            "score": "345"
        }
    ]

```

<br>

#### GET

Array of score objects with UUIDs.

[name] alphanumerical string, length 1-50

[score] alphanumerical string, length 1-50

[id] alphanumerical string, length 32

```
    [
        {
            "name": "Alice",
            "score": "123",
            "id": "ec4fea3e49ca4c229ca2d471dcdde6ac"
        },
        {
            "name": "Bob",
            "score": "345",
            "id": "a8b158c49d8a427b865fd586e5886ea0"
        }
    ]
```
<br>

#### DELETE

Array of deletion objects.

[id] alphanumerical string, length 32

```
    [
        {
            "id": "ec4fea3e49ca4c229ca2d471dcdde6ac"
        },
        {
            "id": "a8b158c49d8a427b865fd586e5886ea0"
        }
    ]
```

<br>

### Simple API

All GET requests with optional ```|``` pipe delimitation. Score objects are formatted ```[name]-[score]```. Deletion objects are formatted ```[id]```. The following endpoints are filled with example data.

<br>

#### Public read-only access

```https://easyhighscores.com/api/public/<public key>```

Returns an array of score objects.

<br>

#### Add and return updated score-list

```https://easyhighscores.com/api/addreturn/<private key>/Alice-123|Bob-345```

Returns an array of score objects with latest score among them.

<br>

#### Add scores

```https://easyhighscores.com/api/add/<private key>/Alice-123|Bob-345```

Returns ```OK```.

<br>

#### Retrieve scores

```https://easyhighscores.com/api/get/<private key>```

Returns an array of score objects.

<br>

#### Delete scores

```https://easyhighscores.com/api/delete/<private key>/ec4fea3e49ca4c229ca2d471dcdde6ac|a8b158c49d8a427b865fd586e5886ea0```

Returns ```OK```.

<br>

#### Top X scores

```https://easyhighscores.com/api/top/<private key>/10```

Returns an array of score objects.

<br>

#### Amount of scores

```https://easyhighscores.com/api/count/<private key>```

Returns an integer.