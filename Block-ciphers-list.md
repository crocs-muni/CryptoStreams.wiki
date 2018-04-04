Cipher name (used in `algorithm`) | State | NumRounds | Block-size Bytes | Key-size Bytes | Note | Licence | Code source
----|----|----|----|----|----|----|----
`AES` | working | 10 | 16 | 16 |  | no | [implementation](https://github.com/kokke/tiny-AES128-C)
`BLOWFISH` | working | 16 | 8 | 4-56 |  | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](https://www.schneier.com/code/vectors.txt)
`MARS` | working | 0-16 (8 always used) | 128 | 128, 192, 256 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), [test vectors](TODO)
`RC6` | working | 0-20 | 128 | 128, 192, 256 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), [test vectors](TODO)
`SERPENT` | working | 0-32 | 128 | 128, 192, 256 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), [test vectors](TODO)
`TWOFISH` | working | 0-16 | 128 | 128, 192, 256 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), [test vectors](TODO)
||
`SIMON` | working | 0-(32-72) | 32-128 | 64-256 | [parametrization](https://en.wikipedia.org/wiki/Simon_(cipher)#Description_of_the_cipher)| no | [implementation](https://github.com/mmeh/simon-speck-cryptanalysis)
`SPECK` | working | 0-(22-34) | 32-128 | 64-256 | [parametrization](https://en.wikipedia.org/wiki/Speck_(cipher)#Cipher_description) | no | [implementation](https://github.com/mmeh/simon-speck-cryptanalysis)
||
`SINGLE-DES` | working | 16 | 64 | 64 | old DES, the last 8 bits of key are discarded | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](http://doc.ntp.org/3-5.93e/authcert.html)
`TRIPLE-DES` | working | 16 | 64 | 192 | the last 8 bits of each subkey are discarded | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](https://github.com/ircmaxell/PHP-PasswordLib/blob/master/test/Data/Vectors/triple-des-3-key-192-64.unverified.test-vectors)
`TEA` | working | 32 | 8 | 16 |  | no | [implementation](https://en.wikipedia.org/wiki/Tiny_Encryption_Algorithm), [test vectors](https://answers.launchpad.net/pycrypto/+question/39595)
||
`RC4` | working | not round-reduced | does not operate on blocks | 5–256 | _It is not block cipher, but it is well-known, therefore it is here. Can be weakened by selection of weak positions._ | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](https://boringssl.googlesource.com/boringssl/+/2490/crypto/cipher/test/cipher_test.txt)