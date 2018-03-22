An exemplary configuration for SHA-3 stream in EACirc:

```JSON
"stream" : {
    "type" : "sha3",
    "source" : {
        "type" : "counter"
    },
    "algorithm" : "Keccak",
    "round" : 3,
    "hash-size" : 32,
    "input-size" : 32
},
```


* `type` : `sha3` selects SHA-3 project
* `source` contains JSON subtree with source of data [Stream](https://github.com/crocs-muni/eacirc/wiki/Streams). Recommended are `counter` or strict avalanche criterion `sac-pcg32`.
* `algorithm` specifies the SHA-3 cipher to use; see [table of hash functions](SHA3-hash-functions).
* `round` limits the number of rounds for the selected algorithm.
* `hash-size` is the length of the output hash in bytes for the algorithm (for supported length see [table of hash functions](SHA3-hash-functions)). *Note:* formerly we had `hash-bitsize` attribute, but the size had to be divisible by 8, so unifying the configuration file with byte sizes simplified process.
* `input-size` defines the length of the hash function's input. It is in bytes, as operation on bits is not available right now.
