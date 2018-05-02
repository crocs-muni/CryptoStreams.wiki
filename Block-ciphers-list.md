Cipher name (used in `algorithm`) | State | Default rounds | Detailed rounds | Block-size Bytes | Key-size Bytes | Note | Licence | Code source
----|----|----|----|----|----|----|----|----
`AES` | working | 10 | 10 | 16 | 16 |  | no | [implementation](https://github.com/kokke/tiny-AES128-C)
`BLOWFISH` | working | 16 | 16 | 8 | 4-56 |  | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](https://www.schneier.com/code/vectors.txt)
`MARS` | working | 0-16 | 0-16 (8 always used) | 16 | 16, 24, 32 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), test vectors
`RC6` | working | 0-20 | 0-20 | 16 | 16, 24, 32 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), test vectors
`SERPENT` | working | 0-32 | 0-32 | 16 | 16, 24, 32 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), test vectors
`TWOFISH` | working | 0-16 | 0-16 | 16 | 16, 24, 32 |  | no | [implementation](https://www.schneier.com/books/applied_cryptography/source.html), test vectors
||
`SIMON` | working | 0-(32-72) | 0-(32-72) | 4-16 | 8-32 | [parametrization](https://en.wikipedia.org/wiki/Simon_(cipher)#Description_of_the_cipher)| no | [implementation](https://github.com/mmeh/simon-speck-cryptanalysis)
`SPECK` | working | 0-(22-34) | 0-(22-34) | 4-16 | 8-32 | [parametrization](https://en.wikipedia.org/wiki/Speck_(cipher)#Cipher_description) | no | [implementation](https://github.com/mmeh/simon-speck-cryptanalysis)
||
`GOST` | working | 32 | 32 | 8 | 32 |  | no | implementation, test vectors
`SINGLE-DES` | working | 16 | 16 | 8 | 7 | basic DES, 7 B of key are expanded to 8 B of input | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](http://doc.ntp.org/3-5.93e/authcert.html)
`TRIPLE-DES` | working | 16 | 16 | 8 | 21 | 3-DES, 21 B expanded to 24 B | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](https://github.com/ircmaxell/PHP-PasswordLib/blob/master/test/Data/Vectors/triple-des-3-key-192-64.unverified.test-vectors)
`TEA` | working | 32 | 32 | 8 | 16 |  | no | [implementation](https://en.wikipedia.org/wiki/Tiny_Encryption_Algorithm), [test vectors](https://answers.launchpad.net/pycrypto/+question/39595)
||
`KASUMI` | working | 8 | 8 | 8 | 16 |  | no | implementation, test vectors
`KUZNYECHIK` | working | 10 | 10 | 16 | 32 |  | no | implementation, test vectors
`MISTY1` | working | 4 | 4*n | 8 | 16 |  | no | implementation, test vectors
`NOEKEON` | working | 16 | 16 | 16 | 16 |  | no | implementation, test vectors
`SHACAL2` | working | 80 | 80 | 32 | 16-64 |  | no | implementation, test vectors
`XTEA` | working | 32 | 32 | 8 | 16 |  | no | implementation, test vectors