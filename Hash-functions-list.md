Table containing some useful information about the SHA-3 candidate functions along with link to authors' website. Further details about the SHA-3 public competition can be found [on NIST's website](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html) or [The SHA-3 Zoo](http://ehash.iaik.tugraz.at/wiki/The_SHA-3_Zoo) at ECRYPT project.

### Finalists

Hash function | Hash size (bytes) | Default rounds | Detailed rounds | Note | References
----|----|----|----|----|----
`Blake` | 28, 32, 48, 64 | 14 | 0-x (l<48 ? 14 : 16)| numRounds not limited | [webpage](http://131002.net/blake/)
`Grostl` | 1-64 | 10 | l<=32 ? 0-10 (10) : 2-x (14) | in higher variant rounds are executed in pairs | [webpage](http://www.groestl.info/)
`JH` | 28, 32, 48, 64 | 42 | 0-x (42) | | [webpage](http://www3.ntu.edu.sg/home/wuhj/research/jh/)
`Keccak` | 28, 32, 48, 64 | 24 | 0-24 | may support arbitrary output length, set hash-size 0 | [webpage](http://keccak.noekeon.org/)
`SHA3` | 28, 32, 48, 64 | 24 | 0-24 | Keccak with some constants changed after the competition | [webpage](http://keccak.noekeon.org/)
`Skein` | 1-64 | 72 | 0-72 (80 for 128 B) | | [webpage](http://www.skein-hash.info/)


### Functions verified by test vectors

Hash function | Hash size (bytes) | Default rounds | Detailed rounds | Note | References
----|----|----|----|----|----
`Abacus` | 1-x (?) | 280 | 1-280 (135) | numRounds only changes dataLength in final() operation | -
`ARIRANG` | 28, 32, 48, 64 | 4 | 0-4 (4) | | [webpage](http://cist.korea.ac.kr/~arirang)
`Aurora` | 28, 32, 48, 64 | 17 | 0-16 (17) | one final round is always added, rounds are executed always 2 together | [webpage](http://www.sony.net/Products/cryptography/aurora/?j-short=aurora)
`Cheetah` | 28, 32, 48, 64 | 16 | l<=32 ? 0-15 (16) : 0-11 (12) | one final round is always added | [webpage](http://www.cryptolux.org/Cheetah)
`CubeHash` | 8-512, divisible by 8 | 8 | 0-x (8) | | [webpage](http://cubehash.cr.yp.to/)
`DCH` | 28, 32, 48, 64 | 4 | 0-x (4) |  | -
`DynamicSHA` | 28, 32, 48, 64 | 16 | 0-16 (16) | (1) | -
`DynamicSHA2` | 28, 32, 48, 64 | 17 | 1-17 (17) | (1) | -
`ECHO` | 1-x | 8 | 1-x l<=32 ? (8) : (10) | | [webpage](http://crypto.rd.francetelecom.com/echo/)
`Hamsi` | 28, 32, 48, 64 | 3 | 0-x (l<=32 3 : 6) | final has extra 6/12 rounds, when limitted rounds then extra numRounds | [webpage](http://homes.esat.kuleuven.be/~okucuk/hamsi/index.html)
`Lesamnta`| 28, 32, 48, 64 | 32 | 0-32 (32) | | [webpage](http://www.hitachi.com/rd/yrl/crypto/lesamnta/)
`Luffa` | 28, 32, 48, 64 | 8 | 0-8 (8) | | [webpage](http://www.hitachi.com/rd/yrl/crypto/luffa/)
`MD6` | 1-64 | 104 | 0-104 (104) | if number of rounds is >104, then 40+(hashLength/4) rounds are used | [webpage](http://groups.csail.mit.edu/cis/md6/)
`SIMD` | 1-64 | 4 | 0-4 (4) | | [webpage](http://www.di.ens.fr/~leurent/simd.html)
`Tangle` | 28, 32, 48, 64, 96, 128 | 80 | 0-x (72, 80, 96, 112, 128, 144) | default number of rounds depends on hahsLength | -
`Twister` | 4-64 (divisible by 4) | 9 | l<=32 ? 0-9 (9) : 0-10 (10) | (2) | -

 * (1) DynamicSHA and DynamicSHA2 implementations have memory defects, but without any effect on test vectors. `Invalid write of size 1 DSHA_sha3.cpp:156` and `Invalid write of size 1 DSHA2_sha3.cpp:156`
 * (2) Twister implementation has memory defects, but without any effect on test vectors. `Invalid write of size 8 Twister_sha3.cpp:799`

### Others (we provide no warranty for these functions)

Hash function | Hash size (bytes) | Default rounds | Detailed rounds | Note | References
----|----|----|----|----|----
`Blender` | any divsible by 2 | 32 | 0-x (32) | round limiting probably does nothing | -
`BMW`| 28, 32, 48, 64 | 16 | 0-16 (16) | name: Blue Midnight Wish | [webpage](http://www.q2s.ntnu.no/sha3_nist_competition/start)
`Boole` | 1-64 | 16 | 0-x (16) | Limiting rounds influences only some register copying (probably not interesting) | -
`CHI` | 28, 32, 48, 64 | 20 | 0-x (l<37.5 ? 20 : 40) | similar small number of rounds (1,2,3 etc) may have same functionality | [webpage](http://www.qualcomm.com.au/CHI.html)
`CRUNCH` | 28, 32, 48, 64 | 244 | 0-x (224) | rounds less than 34 may do nothing (Why? Ondrej writes so.) | -
`ECOH` | | | | no-compile | -
`EDON` | 28, 32, 48, 64 | n/a | n/a | | -
`EnRUPT` | | | | no-compile | -
`ESSENCE` | 16-64 | 32 | 8-x (32) | numRounds must be divisible by 8 | -
`FSB` | | | | no-code | -
`Fugue` | 1-x (?) | 5 |?? ( **5**,6,8,13) | complicated initialization, not sure of supported hash lengths, code unclear | [webpage](http://domino.research.ibm.com/comm/research_projects.nsf/pages/fugue.index.html)
`Khichidi` | 28, 32, 48, 64 | n/a | n/a | | -
`Lane` | 28, 32, 48, 64 | 9 | (6+3,8+4) | confusing, some num rounds not used in code, limited rounds settings is commented | -
`LUX` |  | 16 | | no-compile | -
`MCSSHA3` | 28, 32, 48, 64 | n/a | n/a | | [webpage](http://registercsp.nets.co.kr/hash_competition.htm)
`MeshHash` | 1-4095 | 32 | (32) | number of rounds is internally multiplied by 8, limiting number of rounds probably does nothing | -
`NaSHA` | 28, 32, 48, 64 | n/a | n/a | | [webpage](http://inf.ugd.edu.mk/images/stories/file/Mileva/nasha_hf.html)
`SANDstorm` | | | | no-compile | -
`Sarmal` |28, 32, 48, 64 | 16 | l<=32 ? 0-16 (16) : 0-20 (20)  | | -
`Sgail` | | | | no-code | [webpage](http://www.allicient.co.uk/sgail/)
`Shabal` | 24, 28, 32, 48, 64 | n/a | n/a | | [webpage](http://www.shabal.com/)
`Shamata` | 28, 32, 48, 64 | n/a | n/a | | [webpage](http://www.uekae.tubitak.gov.tr/home.do?ot=1&sid=601&pid=547)
`SHAvite3` | 28, 32, 48, 64 | 12 | l<=32 ? 0-11 (12) : 0-14 (14) | | [webpage](http://www.cs.technion.ac.il/~orrd/SHAvite-3/)
`SpectralHash` | 16-64 (divisible by 4) | n/a | n/a | | -
`StreamHash` | 28, 32, 48, 64 | n/a | n/a | | -
`SWIFFTX` | | | | no-compile | -
`TIB3` | | | | no-compile | -
`Vortex` | 28, 32, 48, 64 | 15 | 0-15 (15) | no-compile | [webpage](http://math.haifa.ac.il/~vortex/)
`WaMM` | 24-256 (divisible by 5) | 2 | 0-x (2) | complicated round handling, may not support arbitraty number of rounds | -
`Waterfall` | 1-64 (divisible by 5) | 20 | 0-x (4+16) | steps done by macros, complicated, number of rounds apply to operation in Final with fixed input (may or may not be interesting) | -
`Tangle2` | ?28, 32, 48, 64, 96, 128? | 80 | ?0-x (72, 80, 96, 112, 128, 144)? | ?default number of rounds depends on hahsLength? | -


### Other well known hash functions

Hash function | Hash size (bytes) | Default rounds | Detailed rounds | Note | References
----|----|----|----|----|----
`Gost` | 32 | 32 | 0-32 | | 
`MD5` | 16 | 64 | 0-64 | | 
`RIPEMD160` | 20 | 80 | 80 | | 
`SHA1` | 20 | 80 | 80 | | 
`SHA2` | 32 | 64 | 64 | | 
`Tiger` | 24 | 23 | 23 | | 
`Whirlpool` | 64 | 10 | 10 | | 


**Hash function**  
Name of the function as submitted to the SHA-3 competition. It is used as a string key constant for function initialization in the configuration. https://github.com/crocs-muni/eacirc/wiki/Project-SHA3-(configuration)

**State**  
Working state in EACirc - ok/no-compile/no-run/no-code.

**OutLengths**  
The competition required the algorithms to support 224, 256, 384, and 512-bit message digests and support a maximum message length of at least 264 bits. However, some hash functions also provide other message digest lengths.

**NumRounds**  
If a function can be reduced in number of rounds, allowed range is stated here. Standard number of rounds is written in parentheses.

**Note**
Any further information, particularly regarding limiting the number of rounds.

**Webpage**  
Link to webpage provided by the authors of the function, as submitted to SHA-3 competition.