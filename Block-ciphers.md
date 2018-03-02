This set of cryptographic function associates well-known block ciphers like AES, DES and others. The functions are round limited if their design allows so.

The code of this generator class is best organised and therefore is the easiest for the addition of other block functions. We will appreciate your submissions (pull requests) for other functions. Also, it can be used for us as an inspiration for other projects in future.

## Project configuration

Example of JSON subtree for AES reduced to 3 rounds in ECB that encrypts counter plaintexts.

```json
"stream" : {
    "type" : "block",
    "init-frequency" : "only-once",
    "algorithm" : "AES",
    "round" : 3,
    "block-size" : 16,
    "plaintext" : {
        "type" : "counter"
    },
    "key-size" : 16,
    "key" : {
        "type" : "pcg32-stream"
    },
    "mode" : "ECB",
    "iv" : {
        "type" : "false-stream"
    }
}
```

*  `algorithm` selects used block cipher. See the list [of implemented functions](Block-ciphers-list) for more information.
*  `round` limits the `algorithm` cipher for given amount of rounds. 0 rounds mean no repetition of the internal loop, but it can still produce randomly looking output because of pre- and post-processing of the data.
*  `block-size` specifies byte length of the input test vectors to the function. We recommend to use multiples of the cipher's block size, but unaligned inputs are not padded or the remainder is discarded.
*  `plaintext` is JSON subtree with a [stream](Streams) of the plaintext input to the cipher. Plaintext has size `block-size`. Allowed values are specified in [stream](Streams) documentation.
*  `key-size` is byte length of the key.
*  `key` is JSON subtree with a [stream](Streams) of the key used in the cipher. Plaintext has size `block-size`. Allowed values are specified in [stream](Streams) documentation.
*  `mode` specifies block cipher mode of operation. Only `ECB` is allowed now, `CBC` would be nice to have.
*  `iv-size` and `iv` are not used with `mode` `ECB`. In future, the meaning would be the same as `key-size` and `key`.