The performance metrics for various schemes are provided by Table below. If not particular mentioned the performance is measured @ OPTIGA™ Trust X I/O interface including data transmission with:
* I2C FS mode (400KHz)
* Without power limitation (see [Solution Reference Manual](https://github.com/Infineon/Assets/raw/master/PDFs/OPTIGA_Trust_X_SolutionReferenceManual_v1.35.pdf) section _4.2 Power Consumption_, p57)
* @ 25°C
* VCC = 3.3V 
 
| Scheme        |  Crypt API Function | Execution Time | Note|
| ------------- |  ------------- | ------------- | ------------- |
| Calculate signature|`optiga_crypt_ecdsa_sign()` FIPS 186-3  | ~60ms  | Toolbox function without message hashing  |
| Verify signature  |  `optiga_crypt_ecdsa_verify()` FIPS 186-3  | ~85ms  |  Toolbox function without message hashing  |
| Diffie Hellman key agreement |  `optiga_crypt_ecdh()` NIST P256 | ~65ms  |  Based on ephemeral keypair  |
| Key pair generation  | `optiga_crypt_ecc_generate_keypair()` NIST P256 | ~80ms  |    |
| Key derivation  | `optiga_crypt_tls_prf_sha256()` SHA256  | ~140ms  |    |
| Hash calculation  | `optiga_crypt_hash_start()` SHA256 , `optiga_crypt_hash_update()`, `optiga_crypt_hash_finalize()`, | ~5Kbps   |  In blocks of 500 bytes   |
