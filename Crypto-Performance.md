The performance metrics for various schemes are provided by Table below. If not particular mentioned the performance is measured @ OPTIGA™ Trust X I/O interface including data transmission with:
* I2C FS mode (400KHz)
* Without power limitation (see [Solution Reference Manual](https://github.com/Infineon/Assets/raw/master/PDFs/OPTIGA_Trust_X_SolutionReferenceManual_v1.35.pdf) section _4.2 Power Consumption_, p57)
* @ 25°C
* VCC = 3.3V 
 
| Scheme        | Scheme        | Crypt API Function | Execution Time| Note|
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Calculate signature| ECDSA FIPS 186-3 | `optiga_crypt_ecdsa_sign()`  | ~60ms  | Toolbox function without message hashing  |
| Verify signature  | ECDSA FIPS 186-3 | `optiga_crypt_ecdsa_verify()`   | ~85ms  |  Toolbox function without message hashing  |
| Diffie Hellman key agreement | ECC NIST P-256 | `optiga_crypt_ecdh()`  | ~65ms  |  Based on ephemeral keypair  |
| Key pair generation  | ECC NIST P-256 | `optiga_crypt_ecc_generate_keypair()` | ~80ms  |    |
| Key derivation  | SHA-256 | `optiga_crypt_tls_prf_sha256()`  | ~140ms  |    |
| Hash calculation  | SHA-256 | `optiga_crypt_hash_start()` , `optiga_crypt_hash_update()`, `optiga_crypt_hash_finalize]()`, | ~5Kbyte/s   |  In blocks of 500 bytes   |
