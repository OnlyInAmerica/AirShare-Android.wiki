# SessionMessage Serialization

Every SessionMessage, regardless of type, has a basic format as follows:

### SessionMessage Byte format

| Byte index | Description          | Notes                                           |
|------------|----------------------|-------------------------------------------------|
|      0     | Version              |                                                 |
|     1-3    | JSON Header Length   | Max size 16.777216 MB                           |
|     3-X    | JSON Header          | X is value specified by JSON Header Length      |
|     X-Y    | Body                 | Y is specified in JSON Header as 'body-length'  |

All integer values are *little endian*.

### SessionMessage JSON Header

| Key        | Description          | Notes                                           |
|------------|----------------------|-------------------------------------------------|
|    type    | SessionMessage type  | current valid types are 'identity', 'filetransfer-offer', 'filetransfer-accept' and 'filetransfer' |
|        | JSON Header Length   | Max size 16.777216 MB                           |
|     3-X    | JSON Header          | X is value specified by JSON Header Length      |
|     X-Y    | Body                 | Y is specified in JSON Header as 'body-length'  |


## SessionMessage Header


## IdentityMessage