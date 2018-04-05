Table containing some useful information about the SHA-3 candidate functions along with link to authors' website. Further details about the SHA-3 public competition can be found [on NIST's website](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html) or [The SHA-3 Zoo](http://ehash.iaik.tugraz.at/wiki/The_SHA-3_Zoo) at ECRYPT project.

### Finalists

Hash function | State | Hash size (bytes) | NumRounds | Note | Webpage
----|----|----|----|----|----
`BLAKE` | ok | 28, 32, 48, 64 | 0-x (l<48 ? 14 : 16) | numRounds not limited | [webpage](http://131002.net/blake/)
`Grostl` | ok | 1-64 | l<=32 ? 0-10 (10) : 2-x (14) | in higher variant rounds are executed in pairs | [webpage](http://www.groestl.info/)
`JH` | ok | 28, 32, 48, 64 | 0-x (42) | | [webpage](http://www3.ntu.edu.sg/home/wuhj/research/jh/)
`Keccak` | ok | 28, 32, 48, 64 | 0-24 | may support arbitrary output length, set hash-size 0 | [webpage](http://keccak.noekeon.org/)
`Skein` | ok | 1-64 | 0-72 (80 for 128 B) | | [webpage](http://www.skein-hash.info/)


### Functions verified by test vectors

Hash function | State | Hash size (bytes) | NumRounds | Note | Webpage
----|----|----|----|----|----
`Abacus` | ok | 1-x (?) | 1-280 (135) | numRounds only changes dataLength in final() operation | -
`ARIRANG` | ok | 28, 32, 48, 64 | 0-4 (4) | | [webpage](http://cist.korea.ac.kr/~arirang)
`AURORA` | ok | 28, 32, 48, 64 | 0-16 (17) | one final round is always added, rounds are executed always 2 together | [webpage](http://www.sony.net/Products/cryptography/aurora/?j-short=aurora)
`Cheetah` | ok | 28, 32, 48, 64 | l<=32 ? 0-15 (16) : 0-11 (12) | one final round is always added | [webpage](http://www.cryptolux.org/Cheetah)
`CubeHash` | ok | 8-512, divisible by 8 | 0-x (8) | | [webpage](http://cubehash.cr.yp.to/)
`DCH` | ok | 28, 32, 48, 64 | 0-x (4) |  | -
`DynamicSHA` | ok (1) | 28, 32, 48, 64 | 0-16 (16) | | -
`DynamicSHA2` | ok (1) | 28, 32, 48, 64 | 1-17 (17) | | -
`ECHO` | ok | 1-x | 1-x l<=32 ? (8) : (10) |  | [webpage](http://crypto.rd.francetelecom.com/echo/)
`Hamsi` | ok | 28, 32, 48, 64 | 0-x (l<=32 3 : 6) | final has extra 6/12 rounds, when limitted rounds then extra numRounds | [webpage](http://homes.esat.kuleuven.be/~okucuk/hamsi/index.html)
`Lesamnta` | ok | 28, 32, 48, 64 | 0-32 (32) |  | [webpage](http://www.hitachi.com/rd/yrl/crypto/lesamnta/)
`Luffa` | ok | 28, 32, 48, 64 | 0-8 (8) | | [webpage](http://www.hitachi.com/rd/yrl/crypto/luffa/)
`MD6` | ok | 1-64 | 0-104 (104) | if number of rounds is >104, then 40+(hashLength/4) rounds are used | [webpage](http://groups.csail.mit.edu/cis/md6/)
`SIMD` | ok | 1-64 | 0-4 (4) | | [webpage](http://www.di.ens.fr/~leurent/simd.html)
`Tangle` | ok | 28, 32, 48, 64, 96, 128 | 0-x (72, 80, 96, 112, 128, 144) | default number of rounds depends on hahsLength | -
`Twister` | ok (2) | 4-64 (divisible by 4) | l<=32 ? 0-9 (9) : 0-10 (10) | | -

 * (1) DynamicSHA and DynamicSHA2 implementations have memory defects, but without any effect on test vectors. `Invalid write of size 1 DSHA_sha3.cpp:156` and `Invalid write of size 1 DSHA2_sha3.cpp:156`
 * (2) Twister implementation has memory defects, but without any effect on test vectors. `Invalid write of size 8 Twister_sha3.cpp:799`

### Others (we provide no warranty for these functions)

Hash function | State | Hash size (bytes) | NumRounds | Note | Webpage
----|----|----|----|----|----
`Blender` | ok | any divsible by 2 | 0-x (32) | round limiting probably does nothing | -
`BMW` | ok | 28, 32, 48, 64 | 0-16 (16) | name: Blue Midnight Wish | [webpage](http://www.q2s.ntnu.no/sha3_nist_competition/start)
`Boole` | ok | 1-64 | 0-x (16) | Limiting rounds influences only some register copying (probably not interesting) | -
`CHI` | ok | 28, 32, 48, 64 | 0-x (l<37.5 ? 20 : 40) | similar small number of rounds (1,2,3 etc) may have same functionality | [webpage](http://www.qualcomm.com.au/CHI.html)
`CRUNCH` | ok | 28, 32, 48, 64 | 0-x (224) | rounds less than 34 may do nothing (Why? Ondrej writes so.) | -
`ECOH` | no-compile | | | | -
`EDON` | ok | 28, 32, 48, 64 | n/a | | -
`EnRUPT` | no-compile | | | | -
`ESSENCE` | ok | 16-64 | 8-x (32) | numRounds must be divisible by 8 | -
`FSB` | no-code | | | | -
`Fugue` | ok | 1-x (?) | ?? ( **5**,6,8,13) | complicated initialization, not sure of supported hash lengths, code unclear | [webpage](http://domino.research.ibm.com/comm/research_projects.nsf/pages/fugue.index.html)
`Khichidi` | ok | 28, 32, 48, 64 | n/a |  | -
`LANE` | ok | 28, 32, 48, 64 | (6+3,8+4) | confusing, some num rounds not used in code, limited rounds settings is commented | -
`LUX` | no-compile |  |  |  | -
`MCSSHA3` | ok | 28, 32, 48, 64 | n/a | | [webpage](http://registercsp.nets.co.kr/hash_competition.htm)
`MeshHash` | ok | 1-4095 | (32) | number of rounds is internally multiplied by 8, limiting number of rounds probably does nothing | -
`NaSHA` | ok | 28, 32, 48, 64 | n/a | | [webpage](http://inf.ugd.edu.mk/images/stories/file/Mileva/nasha_hf.html)
`SANDstorm` | no-compile | | | | -
`Sarmal` | ok | 28, 32, 48, 64 | l<=32 ? 0-16 (16) : 0-20 (20) |  | -
`Sgail` | no-code | | | | [webpage](http://www.allicient.co.uk/sgail/)
`Shabal` | ok | 24, 28, 32, 48, 64 | n/a | | [webpage](http://www.shabal.com/)
`SHAMATA` | ok | 28, 32, 48, 64 | n/a | | [webpage](http://www.uekae.tubitak.gov.tr/home.do?ot=1&sid=601&pid=547)
`SHAvite3` | ok | 28, 32, 48, 64 | l<=32 ? 0-11 (12) : 0-14 (14) | | [webpage](http://www.cs.technion.ac.il/~orrd/SHAvite-3/)
`SpectralHash` | ok | 16-64 (divisible by 4) | n/a | | -
`StreamHash` | ok | 28, 32, 48, 64 | n/a | | -
`SWIFFTX` | no-compile | | | | -
`TIB3` | no-compile | | | | -
`Vortex` | no-compile | 28, 32, 48, 64 | 0-15 (15) | | [webpage](http://math.haifa.ac.il/~vortex/)
`WaMM` | ok | 24-256 (divisible by 5) | 0-x (2) | complicated round handling, may not support arbitraty number of rounds | -
`Waterfall` | ok | 1-64 (divisible by 5) | 0-x (4+16) | steps done by macros, complicated, number of rounds apply to operation in Final with fixed input (may or may not be interesting) | -
`Tangle2` | ok | ?28, 32, 48, 64, 96, 128? | ?0-x (72, 80, 96, 112, 128, 144)? | ?default number of rounds depends on hahsLength? | -


### Other well known hash functions

Hash function | State | Hash size (bytes) | NumRounds | Note | Webpage
----|----|----|----|----|----
Gost | ok | 32 | 0-32 |  | 
MD5 | ok | 16 | 0-64 |  | 
RIPMD160 | ok | 20 | 80 |  | 
SHA1 | ok | 20 | 80 |  | 
SHA256 | ok | 32 | 64 |  | 
Tiger | ok | 24 | 23 |  | 
Whirlpool | ok | 64 | 10 |  | 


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