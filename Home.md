# EACirc streams

*A library and tool for data generation of specifically reduced cryptographic function.*

Welcome. We expect, you are either cryptographer interested in generator tool or [EACirc](https://github.com/crocs-muni/eacirc) developer, who works on this library to modify the generated data. If you want to know more about EACirc workflow, please reffer to [EACirc wiki](https://github.com/crocs-muni/eacirc/wiki).

## Generator tool

TODO: write documentation about generation.

### List of functions

Specific groups of functions are dedicated to cryptographical contests eStream, SHA3 and CAESAR. Similar set of function is implemented in block ciphers stream. These streams are described in dedicated pages.

* [Block ciphers](https://github.com/crocs-muni/eacirc/wiki/Block-ciphers) with config keyword `block`
* [eStream](https://github.com/crocs-muni/eacirc/wiki/eStream) with config keyword `estream`
* [SHA-3](https://github.com/crocs-muni/eacirc/wiki/SHA3) with config keyword `sha3`
* [CAESAR](https://github.com/crocs-muni/eacirc/wiki/CAESAR) will be supported soon

### Direct access to generated data

[If you do not want to generate the data yourself, you can  download already generated data from here.](https://drive.google.com/drive/folders/0B5Z1zst5NzwXQmFKaXgxREJWNk0?usp=sharing).

Used settings was:

* Plaintext was counter.
* Key is random and unchanged for the whole file.
* Function is the first part of the filename, i.e. `AES`.
* Number of rounds is the seconds part of the filename, i.e. 3 rounds for `r3`.
* Block length is the last part of the filename, i.e. 16 B (128 bits) for `b16`.

All the data were generated with generator tool with seed `1fe40505e131963c`.