### message structure

All values are specified in bits unless specified.

#### header
| version  | tkl | oc | code |
| :--: | :--: |  :--: | :--: |
| 4 | 16 (network order) | 4 | 8 |

* tlk = token length in bytes
* oc = number of options present

#### Optional token
| token |
| :--: |
| bytes (optional) |
#### Options (repeating)
| number  | length | pad | value | ... | 
| :--: | :--: |  :--: | :--: | :--: | 
| 4 | 16 (network order) | 4 | bytes | ... |
#### Optional message payload
| payload |
| :-- |
| bytes (optional) |