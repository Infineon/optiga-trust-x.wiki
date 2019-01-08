The performance metrics for various schemes are provided by Table below. If not particular mentioned the performance is measured @ OPTIGA™ Trust X I/O interface including data transmission with:
* I2C FS mode (400KHz)
* Without power limitation (see [Solution Reference Manual](https://github.com/Infineon/Assets/raw/master/PDFs/OPTIGA_Trust_X_SolutionReferenceManual_v1.35.pdf) section _4.2 Power Consumption_, p57)
* @ 25°C
* VCC = 3.3V 
 
| Scheme        |  Crypt API Function | Execution Time | Note|
| ------------- |  ------------- | ------------- | ------------- |
| **Calculate signature**|`optiga_crypt_ecdsa_sign()` FIPS 186-3  | _~60ms_  | w/o message hashing  |
| **Verify signature**  |  `optiga_crypt_ecdsa_verify()` FIPS 186-3  | _~85ms_  |  w/o message hashing  |
| **Diffie Hellman key agreement** |  `optiga_crypt_ecdh()` NIST P256 | _~65ms_  |  Based on ephemeral key pair  |
| **Key pair generation** | `optiga_crypt_ecc_generate_keypair()` NIST P256 | _~80ms_  |    |
| **Key derivation**  | `optiga_crypt_tls_prf_sha256()` TLS PRF SHA256  | _~140ms_  |    |
| **Hash calculation**  | `optiga_crypt_hash_start()` SHA256 , `optiga_crypt_hash_update()`, `optiga_crypt_hash_finalize()`, | _~5kB/s_   |  In blocks of 500 bytes   |
| **Random Number generation**  | `optiga_crypt_random()` | _~5ms-~7ms_   |  Object length 16 bytes, True Random Number Generator |
| **Write data**  | `optiga_util_write_data()` | _~15ms_   |  Object length 100 bytes |
| **Read data**  | `optiga_util_read_data()` | _~9ms_   |  Object length 100 bytes |
