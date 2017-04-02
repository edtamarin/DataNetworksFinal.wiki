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
`<CODE>/<FLAG>/<DATA0>:<DATA1>:...:<DATAn>\r\n`

Where:
* Code is the response code from the server
* Flag denotes whether there is data to be receiver afterwards ("+") or no ("-")
* Everything else is the same

### Data handling
As described above, data is separated with a colon when multiple segments are to be sent. If there is no data to be sent, the data field contains a zero.

## Headers and codes
### Client to server
* AUTH - authorization request
* SELL - request to sell shares
* BUY - request to buy shares
* INFO - request for user info (what does he possess, how much etc.)
* STKI - request stock list
* DEPT - deposit money
### Server to client
In case the client command is deemed invalid, RNV (request not valid) is being sent in the data field.

The codes for the server replies are as follows:
* 101 : AUTH request failed. In that case no data is being sent.
* 102 : SELL request failed. In the that case the reason for failure is being sent:
    * SNF: stocks not found
    * RTL: request too large (the shareholder doesn't have enough)
* 103: BUY request failed. In the that case the reason for failure is being sent:
    * SNF: stocks not found
    * RTL: request too large (there's not enough stocks on the market for that)
    * NEF: not enough funds for this operation
* 104: INFO request failed.
* 105: STKI request failed.
* 106: DEPT request failed.
* 201: AUTH request successful. No data is sent.
* 202: SELL request successful. Returns updated info on user's stocks. Format: `stockName:quantity:expectedProfit`
* 203: BUY request successful. Returns updated info on user's stocks.Format: `stockName:quantity:balance`
* 204: INFO request successful. Returns info on user's stocks. Format: `stockName:quantity`, multiple messages possible
* 205: STKI request successful. Returns info on all stocks registered. Format: `dealer:quantity:sellingPrice`, multiple messages possible.
* 206: DEPT request successful. Returns balance.
