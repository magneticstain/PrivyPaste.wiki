An HTTP API is included with PrivyPaste. This document will list the various functionalities that the API provides and how to use them.

# URL Schema
The URL schema followed is shown below.

```
http(s)://www.example.com/PrivyPaste/api/{api_version_number}/{element}/{action}/{constraints}
```

An example can be seen here, where:

1. The API version is `v1`
2. The element we're modifying is `paste`
3. The action we're taking is retrieving a paste
4. The constrains are the paste UID, with the UID = 61e7bb39

```
https://www.example.com/PrivyPaste/api/v1/paste/get/?uid=61e7bb39
```

The current API version in use on the production build is **v1**.

# Elements
The following elements are in use at this time:

* **Paste**: functionality related to adding, updating, editing, or otherwise manipulating a paste and the text contained within it.

# Actions
There are numerous actions that can be taken on any element. The list below details all elements in use,  what actions can be taken upon them, and any constraints that may be used.

* **Paste**
 * `add`: insert a raw paste into the database
  * *paste*: the raw text comprising the paste. *UTF-8 encoding is supported*.
 * `get`: retrieve a previously-stored paste from the database
  * *uid*: the paste uid returned after using the `add` action.