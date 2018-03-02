An exemplary configuration for eSTREAM stream in EACirc:

```JSON
"stream-a" : {
    "type" : "estream",
    "generator" : "pcg32",
    "init-frequency" : "only-once",
    "algorithm" : "Salsa20",
    "round" : 3,
    "block-size" : 16,
    "plaintext-type" : {
        "type" : "counter"
    },
    "key-type" : "random",
    "iv-type" : "zeros"
}
```

* `type` : `estream` selects eSTREAM project.
* `generator` selects the source of randomness for the computation. Currently is unused, but setting it to `pcg32` is a safe approach.
* `init-frequency` will allow reinitialization of the function (new IV and key). Currently is allowed only `only-once` value, which use the setup from beginning for the whole run.
* `algorithm` specifies the eSTREAM cipher to use; see [table of ciphers](eStream-ciphers).
* `round` limits the number of rounds for the selected algorithm.
* `plaintext_type` contains JSON subtree with plaintext source [Stream](https://github.com/crocs-muni/eacirc/wiki/Streams). Recommended are `zeros`, `counter` or strict avalanche criterion `sac-pcg32`.
* `key-type` selects key content for ciphers, TODO: change this to streams.
* `iv-type` selects initialization vector content for ciphers, TODO: change this to streams.
