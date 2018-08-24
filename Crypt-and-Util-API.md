<a name="crypt_util_api"></a>

[tocstart]: # (toc start)

  * optiga_crypt.h
    * [optiga_crypt_random](#optiga_crypt_random)
    * [optiga_crypt_hash_start](#optiga_crypt_hash_start)
    * [optiga_crypt_hash_update](#optiga_crypt_hash_update)
    * [optiga_crypt_hash_finalize](#optiga_crypt_hash_finalize)
    * [optiga_crypt_ecc_generate_keypair](#optiga_crypt_ecc_generate_keypair)
    * [optiga_crypt_ecdsa_sign](#optiga_crypt_ecdsa_sign)
    * [optiga_crypt_ecdsa_verify](#optiga_crypt_ecdsa_verify)
    * [optiga_crypt_ecdh](#optiga_crypt_ecdh)
    * [optiga_crypt_tls_prf_sha256](#optiga_crypt_tls_prf_sha256)
  * optiga_util.h
    * [optiga_util_open_application](#optiga_util_open_application)
    * [optiga_util_read_data](#optiga_util_read_data)
    * [optiga_util_read_metadata](#optiga_util_read_metadata)
    * [optiga_util_write_data](#optiga_util_write_data)
    * [optiga_util_write_metadata](#optiga_util_write_metadata)

[tocend]: # (toc end)

# <a name="optiga_crypt_random"></a>optiga_crypt_random

  * **Prototype**
	```
	optiga_lib_status_t optiga_crypt_random(optiga_rng_type_t rng_type,
											uint8_t * random_data,
											uint16_t random_data_length)
	```
  * **Description:**  Generate random number of given random_type
  * **Arguments:**
	* `rng_type`:  Type of random number generator
	  * `OPTIGA_TRNG`
	  * `OPTIGA_DRNG`
	* `random_data`: Pointer to the buffer to hold the random bytes.
	* `random_data_length`: Length of the random bytes to be generated.
  * **Returns:** 
    * `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
  * **Example:**
  ```
	int32_t example_toolbox_random(Void)
	{
		optiga_lib_status_t status = (int32_t)OPTIGA_LIB_ERROR;
		uint8_t 			p_random[32];
		uint16_t			random_len = 32;

		printf("Generate Random Number\n");

		status = optiga_crypt_random(OPTIGA_TRNG, p_random, random_len);
		if(OPTIGA_LIB_SUCCESS != status)
		{
			sprintf(stderr, "Generate Random Number - Failed: 0x%04X\n", (int32_t)status);
		}
		else
		{
			printf("Generate Random Number is successful\n");
		}

		return status;
	}
  ```
  
# <a name="optiga_crypt_hash_start"></a>optiga_crypt_hash_start

* **Prototype**
```
optiga_lib_status_t optiga_crypt_hash_start(optiga_hash_context_t * hash_ctx)
```
* **Description:**   Initialize the hash context and export the same to host. No options to hash the data... use #optiga_crypt_hash_continue to hash the data.
* **Arguments:**
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**

# <a name="optiga_crypt_hash_update"></a>optiga_crypt_hash_update

* **Prototype**
```
optiga_lib_status_t optiga_crypt_hash_start(optiga_hash_context_t * hash_ctx,
                                            bool_t source_of_data_to_hash,
                                            void * data_to_hash)
```
* **Description:**    Continue hashing for the given data and export the context. If source_of_data_to_hash = 1, Then source of data is from OPITGA (#hash_data_in_optiga_t). If source_of_data_to_hash = 0, Then source of data is from Host (#hash_data_from_host_t). Based on source type, data_to_hash is internally considered accordingly.<br>
* **Arguments:**
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**

# <a name="optiga_crypt_hash_finalize"></a>optiga_crypt_hash_finalize

* **Prototype**
```
optiga_lib_status_t optiga_crypt_hash_finalize(optiga_hash_context_t * hash_ctx,
                                               uint8_t * hash_output)
```
* **Description:**    Finalize the hash context and export to the output buffer. No options to hash the data... use continue to hash the data
* **Arguments:**
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
	* `hash_output`:   Pointer to the buffer which holds the finalized hash.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**

# <a name="optiga_crypt_ecc_generate_keypair"></a>optiga_crypt_ecc_generate_keypair

* **Prototype**
```
optiga_lib_status_t optiga_crypt_ecc_generate_keypair(optiga_ecc_curve_t curve_id,
                                                      optiga_key_usage_t key_usage,
                                                      optiga_key_id_t private_key,
                                                      uint8_t * public_key,
                                                      uint16_t * public_key_length)
```
* **Description:**     To generate a ecc keypair.
* **Arguments:**
	* `curve_id`:              Curve to use for key generation.
		* `OPTIGA_ECC_NIST_P_256`
		* `OPTIGA_ECC_NIST_P_384`
	* `key_usage`:             Defines the purpose of the private key generated and stored in OPTIGA. Parameters can be combined via '|' (OR) operator
		* `OPTIGA_KEY_USAGE_AUTHENTICATION`
		* `OPTIGA_KEY_USAGE_SIGN`
		* `OPTIGA_KEY_USAGE_KEY_AGREEMENT`
	* `private_key`:           OID to store private key generated by securiy chip.
	* `public_key`:            Pointer to a buffer to store the generated public key.
	* `public_key_length`:     Pointer to a variable which holds the size of the public key buffer. 
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**
	```
	int32_t example_toolbox_genkey( void )
	{
		optiga_lib_status_t status = OPTIGA_LIB_ERROR;
		uint8_t public_key [100];
		size_t public_key_len = sizeof( public_key );

		printf("Generate Public Private Key Pair\n");

		//invoke optiga command to generate a key pair.
		status = optiga_crypt_ecc_generate_keypair( OPTIGA_ECC_NIST_P_256,
												OPTIGA_KEY_USAGE_KEY_AGREEMENT | OPTIGA_KEY_USAGE_AUTHENTICATION,
												OPTIGA_KEY_STORE_ID_E0F0,
												public_key,
												(uint16_t *)&public_key_len ) ;
		if ( status != OPTIGA_LIB_SUCCESS )
		{
			sprintf(stderr, "Generate Public Private Key Paire - Failed: 0x%04X\n", (int32_t)status);
		}

		return status;
	}
	```
	
# <a name="optiga_crypt_ecdsa_sign"></a>optiga_crypt_ecdsa_sign

* **Prototype**
```
optiga_lib_status_t optiga_crypt_ecdsa_sign(uint8_t * digest,
                                            uint8_t digest_length,
                                            optiga_key_id_t private_key,
                                            uint8_t * signature,
                                            uint8_t * signature_length)
```
* **Description:**     To generate the signature for the given digest using the private key from the security chip. The private key oid can be either from the session (volatile) or key store (non volatile). If the private key is not available in the respective OID, this would lead to an error.
* **Arguments:**
	* `digest`:              Pointer to a buffer which has digest to be signed.
	* `digest_length`:       Length of the digest.
	* `private_key`:         OID which has signing private key.
	* `signature`:           Pointer to the buffer which will hold the signature.
	* `signature_length`:    Pointer to the variable which holds length of the signature written.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**
	```
	int32_t example_toolbox_signature(Void)
	{
		optiga_lib_status_t status = (int32_t)OPTIGA_LIB_ERROR;
		uint8_t 			p_out[70];
		uint16_t			out_len = 0;

		uint8_t p_example_data[32] = {
				0x22, 0xea, 0x01, 0xd4, 0x0b, 0x23, 0xb2, 0x45,
				0x7c, 0x42, 0xdf, 0x3c, 0xfb, 0x0d, 0x33, 0x10,
				0xb8, 0x49, 0xb7, 0xaa, 0x0a, 0x85, 0xde, 0xe7,
				0x6a, 0xf1, 0xac, 0x31, 0x31, 0x1e, 0x8c, 0x4b
		};

		printf("Calculate Signature\n");
		status = optiga_crypt_ecdsa_sign(p_example_data, sizeof(p_example_data), eFIRST_DEVICE_PRIKEY_1, sizeof(p_out), p_out, &out_len);
		if(OPTIGA_LIB_SUCCESS != status)
		{
			sprintf(stderr, "Calculate Signature - Failed: 0x%04X\n", (int32_t)status);
		}
		else
		{
			printf("Calculate Signature is successful\n");
			status = OPTIGA_LIB_SUCCESS;
		}

		return status;
	}
	```