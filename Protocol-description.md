#### 32bit header
| version  | tkl | oc | code |
| :--: | :--: |  :--: | :--: |
| 4 | 16 (network order) | 4 | 8 |
#### Optional token
| token |
| :--: |
| bytes (optional) |
#### Options (repeating)
| number  | length | pad | value | ... | 
| :--: | :--: |  :--: | :--: | :--: | 
| 4 | 16 (network order) | 4 | bytes | ... |
#### Optkonal message payload
| payload |
| :-- |
| bytes (optional) |
