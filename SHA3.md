This project analyses security of candidate SHA-3 hash functions. Several usage modes are possible. For more information on SHA-3 candidate hash functions and project background, see the [official SHA-3 competition webpage](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html).

## Project configuration
* stream `type`: `sha-3`
* project-specific configuration: [SHA-3 subtree in configuration](Project-SHA3-\(configuration\))
* [SHA-3 candidate functions](SHA3-hash-functions)



## Developer documentation

According to SHA-3 competition specification, all candidate algorithms must support 224, 256, 384, and 512-bit message digests, and must support a maximum message length of at least 264 bits. For function-specific information, refer to [hash function table](SHA3-hash-functions).

The project functionality is separated into several files:
  * `sha3_stream`  
    The main project file, implements [`stream` interface](https://github.com/crocs-muni/eacirc/wiki/Streams). Contains method `next()` for outputing a test vector.
  * `sha3_factory`  
    This file contains links all the SHA-3 ciphers and contains factory that initializes the selected cipher for the computation.
  * `sha3_interface`  
    The interface provides unified access to all eSTREAM ciphers.
  * `hash_functions`  
    This folder contains files with general macros used in unified cipher interface and subfolders for cipher source codes.
