# Communication protocols
## Structure
The message structure is as follows:
### Client to server
`<HEADER>/<DATA0>:<DATA1>:...:<DATAn>\r\n`

Where:
* Header specifies the type of request, see below
* DATAn field contain the message. If there is a need to send two separate pieces of data (e.g login/password), they are divided by a colon.
* The message always ends with `\r\n`

### Server to client
`<CODE>/<DATA0>:<DATA1>:...:<DATAn>\r\n`

Where:
* Code is the response code from the server
* Everything else is the same

## Headers and codes
### Client to server
* AUTH - authorization request
* SELL - request to sell shares
* BUY - request to buy shares
* INFO - request for user info (what does he possess, how much etc.)
### Server to client