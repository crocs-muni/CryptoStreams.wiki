A table containing an overview of stream functions included in CryptoStreams. Read more about [eStream project](http://www.ecrypt.eu.org/stream/project.html) on its website. Other functions are documented below finalists.

There were two profiles of eSTREAM competition - hardware aimed functions and software aimed functions.

## Profile software finalists

Cipher | State | Default rounds | Detailed rounds | Note | License | References
----|----|----|----|----|----|----
`HC-128` | ok | no | no (note 1) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/hcpf.html)
`Rabbit` | ok | 4 | 0-4(4) (note 2) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/rabbitpf.html)
`Salsa20` | ok | 20 | 0-20(20) (note 3) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/salsa20pf.html)
`SOSEMANUK` | ok | 25 | 0-25 (25) (note 4) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/sosemanukpf.html)

* (note 1) HC-128 implementations remained unchanged. The `step` of HC is specific for given memory address. Note that HC has block size 512 bits (16 * 32 bits).
* (note 2) Rabbit has 4 rounds of key and iv setup, which is reduced by us. Therefore, this reduction is more similar to weakening the key (the key with bias, or key of zeroes...), than common round reduction.
* (note 3) Uses _double rounds_. It decreases the round counter by 2 and during these _double rounds_ are all state variables updated twice. Cannot be trivially split. Therefore running Salsa reduced to 1 round is the same, as 2 rounds.
* (note 4) `SOSEMANUK` internally uses `SERPENT` function reduced to 1 round. The number of rounds of `SOSEMANUK` is the number of iterations of this SERPENT1.

## Profile hardware finalists

Cipher | State | Default rounds | Detailed rounds | Note | License | References
----|----|----|----|----|----|----
`Grain` | ok | 13 | **1**-13 (13) (note 1) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/grainpf.html)
`MICKEY` | ok | 0-8 | 0-8 | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/mickeypf.html)
`Trivium` | ok | 9 | 0-9 (9) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/triviumpf.html)
|||||
`F-FCSR` | ok | 5 | **1**-5 (5) | | Free for any use | [phase 3+](http://www.ecrypt.eu.org/stream/ffcsrpf.html)

* (note 1) Grain do not use rounds. But we reduced the addition of the state to the keystream. The lower rounds you set, the fewer `uint32_t` of the state will `xored` to the state. Setting 0 rounds has the same behavior as setting 1 round.

## Other stream ciphers

Cipher | State | Default rounds | Detailed rounds | Key size (Bytes) | License | Note
----|----|----|----|----|----|----
`RC4` | working | - | not round-reduced | 5–256 | no | [implementation](https://github.com/B-Con/crypto-algorithms), [test vectors](https://boringssl.googlesource.com/boringssl/+/2490/crypto/cipher/test/cipher_test.txt)
`Chacha` | working | 20 | 0-20 (20) | 32 | Free for any use | Successor of Salsa20, not directly eStream candidate | 

## Complete table of eSTREAM candidates

*Please note that maintaining all the candidates is difficult, so we guarantee working state only for the finalists. We did our best to ensure correct implementation and round reductions for them.*

Cipher | State | Default rounds | Detailed rounds | Note | License | References
----|----|----|----|----|----|----
`ABC` | no-run | - | - | passing same streams for output every time, not used | ? | [phase 2](http://www.ecrypt.eu.org/stream/abcp2.html) 
`Achterbahn` | ok | n/a | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/achterbahnp2.html)  
`CryptMT` | no-run | - | - | seems to work in Ubuntu, not in win | Free for noncommercial use | [phase 3](http://www.ecrypt.eu.org/stream/cryptmtp3.html)  
`DECIM` | ok | 8 | 1-8 (8) | | Partly patented, but freely available | [phase 3](http://www.ecrypt.eu.org/stream/decimp3.html)
`DICING` | ok | n/a | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/dicingp2.html)
`Dragon` | ok | 16 | 0-16 `DRAGON_MIXING_STAGES` | | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/dragonp3.html)
`Edon80` | no-run | - | - | cannot use 128b IV (only 80b) | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/edon80p3.html)
`F-FCSR` | ok | n/a | n/a | | Free for any use | [phase 3+](http://www.ecrypt.eu.org/stream/ffcsrpf.html)
`Frogbit` | no-code | - | - | | ? | [phase 1](http://www.ecrypt.eu.org/stream/frogbit.html)
`Fubuki` | ok | 4 | 1-32 (4) | | ? | [phase 1](http://www.ecrypt.eu.org/stream/cryptmtfubuki.html)
`Grain` | ok | 13 | 1-13 (13) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/grainpf.html)
`HC-128` | ok | - | - | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/hcpf.html)
`Hermes` | ok | 10 | 1-13 (10) | | ? | [phase 2](http://www.ecrypt.eu.org/stream/hermes8p2.html)
`LEX` | ok | 10 | 1-10 (10) | rounds up to 14 when altering internal constant, rounds only limit number of output bytes (4 per round), not their strength! | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/lexp3.html)
`MAG` | ok | n/a | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/mag.html)
`MICKEY` | no-cycles | n/a | n/a | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/mickeypf.html)
`Mir-1` | ok | n/a | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/mir1.html)
`Moustique` | no-compile | - | - | | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/mosquitop3.html)
`NLS` | no-compile | - | - | | Free for any use | [phase 3](http://www.ecrypt.eu.org/stream/nlsp3.html)
`Phelix` | no-code | - | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/phelixp2.html)
`Polar Bear` | no-compile | - | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/polarbearp2.html)
`Pomaranch` | ok | n/a | n/a | | Free for noncommercial use | [phase 3](http://www.ecrypt.eu.org/stream/pomaranchp3.html)
`Py` | ok | n/a | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/pyp2.html)
`Rabbit` | ok | 4 | 1-4 (4) iterations of keystream preparation | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/rabbitpf.html)
`Salsa20` | ok | 20/12 | 1-20 (20/12) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/salsa20pf.html)
`SFINKS` | ok | n/a | n/a | | ? | [phase 1](http://www.ecrypt.eu.org/stream/sfinks.html)
`SOSEMANUK` | ok | 25 | 1-25 (25) | | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/sosemanukpf.html)
`SSS` | no-code | - | - | | ? | [phase 1](http://www.ecrypt.eu.org/stream/sss.html)
`TRBDK3 YAEA` | no-code | - | - | | ? | [phase 1](http://www.ecrypt.eu.org/stream/trbdk3.html)
`Trivium` | no-compile (minGW), no-run (MSVS) | - | Should be working! | Free for any use | [portfolio](http://www.ecrypt.eu.org/stream/triviumpf.html)
`TSC-4` | ok | 32 | 1-32 (32) | | does not generate any output until round 9 | [phase 2](http://www.ecrypt.eu.org/stream/tsc3p2.html)
`VEST` | no-code | - | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/vestp2.html)
`WG` | ok | n/a | n/a | | ? | [phase 2](http://www.ecrypt.eu.org/stream/wgp2.html)
`Yamb` | no-compile (minGW), ok (MSVS) | n/a | used to compile! | ? | [phase 1](http://www.ecrypt.eu.org/stream/yamb.html)
`Zk-Crypt` | no-run | - | - | | ? | [phase 2](http://www.ecrypt.eu.org/stream/zkcryptp2.html)

**Cipher**  
Name of the function as submitted to the eStream competition.

**State**  
Working state in EACirc - 'ok'/'no-compile'/'no-run'/'no-code'.

**NumRounds**  
If a function can be reduced in the number of rounds, allowed range is stated here. The standard number of rounds is written in parentheses.

**Note**
Any further information, particularly regarding limiting the number of rounds.

**License**  
The license of hash function's code. For more details, see function's webpage.

**Webpage**  
Link to the webpage provided by the authors of the function, as submitted to the SHA-3 competition.