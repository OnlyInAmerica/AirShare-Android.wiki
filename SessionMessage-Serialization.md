# SessionMessage Serialization

Every SessionMessage, regardless of type, has a basic byte format and JSON header:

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
|     id     | Message Id           | Used for acknowledgement                        |
|    type    | SessionMessage type  | Specifies message type                          |
|body-length | Body Length          |                                                 |

## IdentityMessage
In addition to the SessionMessage JSON entries:

| Key        | Description          | Notes                                           |
|------------|----------------------|-------------------------------------------------|
|    type    | 'identity'           |                                                 |
|    alias   | username (optional)  |                                                 |
|    pubkey  | public key           | Hex string                                      |

## FileTransferMessage
In addition to the SessionMessage JSON entries:

| Key        | Description          | Notes                                           |
|--------------------------|----------------------|-------------------------------------------------|
|    type                  | 'filetransfer-offer', 'filetransfer-accept', or 'filetransfer'|        |
|  filename                |file name and extension  |                                              |
|filetransfer-offer-length | file length in bytes    | Used by offer and accept messages to indicate the file length to expect without including the actual contents in the message body |
