An exemplary configuration for SHA-3 stream in EACirc:

```JSON
"stream-a" : {
    "type" : "sha3",
    "source" : {
        "type" : "counter"
    },
    "algorithm" : "Keccak",
    "round" : 3,
    "hash-bitsize" : 256
},
```


* `type` : `sha3` selects SHA-3 project
* `source` contains JSON subtree with source of data [Stream](https://github.com/crocs-muni/eacirc/wiki/Streams). Recommended are `counter` or strict avalanche criterion `sac-pcg32`.
* `algorithm` specifies the SHA-3 cipher to use; see [table of hash functions](SHA3-hash-functions).
* `round` limits the number of rounds for the selected algorithm.
* `hash-bitsize` is the length of the output hash in bits for the algorithm (for supported length see [table of hash functions](SHA3-hash-functions)).
