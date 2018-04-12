Generator `hash` server as a base class for SHA-3 candidates functions and other hash functions.

For more information on SHA-3 candidate hash functions and project background, see the [official SHA-3 competition webpage](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html). Hash functions used in CryptoStreams should be enough documented at [hash functions list](Hash-functions-list)

## Project configuration
* stream `type`: `hash`
* stream-specific configuration: [hash sub-tree in configuration](Hash-\(configuration\))
* [hash functions list](Hash-functions-list)


## Developer documentation

According to SHA-3 competition specification, all candidate algorithms must support 224, 256, 384, and 512-bit message digests, and must support a maximum message length of at least 264 bits. Other hash functions have different sizes, for function-specific information, refer to [hash functions list](Hash-functions-list).

The project functionality is separated into several files:
  * `hash_stream`  
    The main project file, implements [`stream` interface](https://github.com/crocs-muni/eacirc/wiki/Streams). Contains method `next()` for outputing a test vector.
  * `hash_factory`  
    This file contains links all the hash functions and contains factory that initializes the selected function for the computation.
  * `hash_interface`  
    The interface provides unified access to all hash functions.
  * Directories `sha3` and `hash`  
    These folders contain `hash_functions` folders with sub-folders for concrete implementation.
