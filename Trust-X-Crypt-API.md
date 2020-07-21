<a name="crypt_api"></a>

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

[tocend]: # (toc end)

# <a name="optiga_crypt_random"></a>optiga_crypt_random

  * **Prototype**
	```c
	optiga_lib_status_t optiga_crypt_random(optiga_rng_type_t rng_type,
                                            uint8_t * random_data,
                                            uint16_t random_data_length);
	```
  * **Description:**  Generate random number of given random_type
  * **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
  * **Arguments:**
	* `rng_type`:  Type of random number generator
	  * `OPTIGA_RNG_TYPE_TRNG`
	  * `OPTIGA_RNG_TYPE_DRNG`
	* `random_data`: Pointer to the buffer to hold the random bytes.
	* `random_data_length`: Length of the random bytes to be generated.
  * **Returns:** 
    * `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
    * `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
  * **Example:**
  ```c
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
```c
optiga_lib_status_t optiga_crypt_hash_start(optiga_hash_context_t * hash_ctx)
```
* **Description:**   Initialize the hash context and export the same to host. No options to hash the data... use #optiga_crypt_hash_continue to hash the data.
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**

# <a name="optiga_crypt_hash_update"></a>optiga_crypt_hash_update

* **Prototype**
```c
optiga_lib_status_t optiga_crypt_hash_update(optiga_hash_context_t * hash_ctx,
                                            bool_t source_of_data_to_hash,
                                            void * data_to_hash);
```
* **Description:**    Continue hashing for the given data and export the context. If source_of_data_to_hash = 1, Then source of data is from OPITGA (#hash_data_in_optiga_t). If source_of_data_to_hash = 0, Then source of data is from Host (#hash_data_from_host_t). Based on source type, data_to_hash is internally considered accordingly.
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**

# <a name="optiga_crypt_hash_finalize"></a>optiga_crypt_hash_finalize

* **Prototype**
```c
optiga_lib_status_t optiga_crypt_hash_finalize(optiga_hash_context_t * hash_ctx,
                                               uint8_t * hash_output)
```
* **Description:**    Finalize the hash context and export to the output buffer. No options to hash the data... use continue to hash the data
  * **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
	* `hash_output`:   Pointer to the buffer which holds the finalized hash.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**

# <a name="optiga_crypt_ecc_generate_keypair"></a>optiga_crypt_ecc_generate_keypair

* **Prototype**
```c
optiga_lib_status_t optiga_crypt_ecc_generate_keypair(optiga_ecc_curve_t curve_id,
                                                      uint8_t key_usage,
                                                      bool_t export_private_key,
                                                      void * private_key,
                                                      uint8_t * public_key,
                                                      uint16_t * public_key_length);
```
* **Description:**     To generate a ecc keypair.
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `curve_id`:              Curve to use for key generation.
		* `OPTIGA_ECC_NIST_P_256`
		* `OPTIGA_ECC_NIST_P_384`
	* `key_usage`:             Defines the purpose of the private key generated and stored in OPTIGA. Parameters can be combined via '|' (OR) operator
		* `OPTIGA_KEY_USAGE_AUTHENTICATION`
		* `OPTIGA_KEY_USAGE_SIGN`
		* `OPTIGA_KEY_USAGE_KEY_AGREEMENT`
	* `export_private_key`:   
		* `TRUE (1)` Exports both private key and public key to the host
		* `FALSE (0)` Exports only public key to the host. The input key_usage is ignored.
	* `private_key`:           OID to store private key generated by securiy chip.  Private Key can either be a non-volatile Device Private Key OR a Session Context for volatile Device Private Key, in which case the generated Key has to be stored in the respective Session Context and can later be addressed, i.e. Private Key OIDs: 0xE0F1, 0xE0F2, 0xE0F3; Session Context OIDs: 0xE100, 0xE101, 0xE102, 0xE103  
	* `public_key`:            Pointer to a buffer to store the generated public key.
	* `public_key_length`:     Pointer to a variable which holds the size of the public key buffer. 
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**
	```c
	int32_t example_toolbox_genkey( void )
	{
		optiga_lib_status_t status = OPTIGA_LIB_ERROR;
		uint8_t public_key [100];
		size_t public_key_len = sizeof( public_key );

		printf("Generate Public Private Key Pair\n");

		//invoke optiga command to generate a key pair.
		status = optiga_crypt_ecc_generate_keypair( OPTIGA_ECC_NIST_P_256,
                                                    OPTIGA_KEY_USAGE_KEY_AGREEMENT | OPTIGA_KEY_USAGE_AUTHENTICATION,
                                                    FALSE,												 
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
```c
optiga_lib_status_t optiga_crypt_ecdsa_sign(uint8_t * digest,
                                            uint8_t digest_length,
                                            optiga_key_id_t private_key,
                                            uint8_t * signature,
                                            uint8_t * signature_length);
```
* **Description:**     To generate the signature for the given digest using the private key from the security chip. The private key oid can be either from the session (volatile) or key store (non volatile). If the private key is not available in the respective OID, this would lead to an error.
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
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
	```c
	optiga_lib_status_t example_optiga_crypt_ecdsa_sign(void)
	{
		uint8_t digest [] = {
			// Digest to be signed.. 
			// Size of digest to be chosen based on Curve
			0x61, 0xC7, 0xDE, 0xF9, 0x0F, 0xD5, 0xCD, 0x7A, 
			0x8B, 0x7A, 0x36, 0x41, 0x04, 0xE0, 0x0D, 0x82, 
			0x38, 0x46, 0xBF, 0xB7, 0x70, 0xEE, 0xBF, 0x8F, 
			0x40, 0x25, 0x2E, 0x0A, 0x21, 0x42, 0xAF, 0x9C,
		};   

		uint8_t signature [80];     //To store the signture generated
		uint16_t signature_length = sizeof(signature);

		optiga_lib_status_t return_status;

		do
		{
			/**
			 * Sign the digest -
			 *       - Use Private key from Key Store ID E0F0 
			 */
			return_status = optiga_crypt_ecdsa_sign(digest,
								sizeof(digest),
								OPTIGA_KEY_STORE_ID_E0F0,
								signature, 
								&signature_length);

			if (OPTIGA_LIB_SUCCESS != return_status)
			{
				// Signature generation failed
				break;
			}

		} while(FALSE);

		return return_status;
	}
	```
* **Note:**
the signature has the following form:
```
0x000000: 02 20 38 0f 56 c8 90 53 18 9d 8f 58 b4 46 35 a0 . 8.V..S...X.F5.
0x000010: d7 07 63 ef 9f a2 30 64 93 e4 3d bf 7b db 57 a1 ..c...0d..=.{.W.
0x000020: b6 d7 02 20 4f 5e 3a db 6b 1a eb ac 66 9a 15 69 ... O^:.k...f..i
0x000030: 0d 7d 46 5b 44 72 40 06 a5 7b 06 84 0f d7 6e 0f .}F[Dr@..{....n.
0x000040: 4b 45 7f 50                                     KE.P 
```

Which has two DER encoded integers:

**r:**
```
0x000000: 02 20 38 0f 56 c8 90 53 18 9d 8f 58 b4 46 35 a0 . 8.V..S...X.F5.
0x000010: d7 07 63 ef 9f a2 30 64 93 e4 3d bf 7b db 57 a1 ..c...0d..=.{.W.
0x000020: b6 d7
```
**s:**
 ```
0x000020:       02 20 4f 5e 3a db 6b 1a eb ac 66 9a 15 69 ... O^:.k...f..i
0x000030: 0d 7d 46 5b 44 72 40 06 a5 7b 06 84 0f d7 6e 0f .}F[Dr@..{....n.
0x000040: 4b 45 7f 50   
```

Different crypto libraries work with signatures differently, in general it's required to append a couple of bytes to this signature: SEQUENCE tag which is 0x30 and a length of the sequence, which is in **this case** is 0x44

# <a name="optiga_crypt_ecdsa_verify"></a>optiga_crypt_ecdsa_verify

* **Prototype**
```c
optiga_lib_status_t optiga_crypt_ecdsa_verify(uint8_t * digest,
                                              uint8_t digest_length,
                                              uint8_t * signature,
                                              uint16_t signature_length,
                                              uint8_t public_key_source_type,
                                              void * public_key);
```
* **Description:**     Verifies the signature over the given provided with the input data using public key.
 *
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `digest`:              Pointer to a buffer which has digest to be signed.
	* `digest_length`:       Length of the digest.
	* `signature`:           Pointer to a given signature buffer, must not be NULL.
	* `signature_length`:    Length of signature
	* `public_key_source_type`:    Public key from host / public key of certificate OID from OPTIGA. Value must be one of the below
		* `OPTIGA_CRYPT_OID_DATA`: if the public key is to used from the certificate data object from OPTIGA.
		* `OPTIGA_CRYPT_HOST_DATA`: if the public key is provided by host.
	* `public_key`:    Public key from host / public key of certificate OID. Value must be one of the below
		* For certificate OID, pointer OID value must be passed.
		* For Public key from host, pointer to #public_key_from_host_t instance.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**
```c
static uint8_t public_key [] = {
    //BitString Format
    0x03,
        //Remaining length
        0x42, 
            //unused bits
            0x00,
            //Compression format
            0x04,
            //Public Key
            0x8b,0x88,0x9c,0x1d,0xd6,0x07,0x58,0x2e,
            0xd6,0xf8,0x2c,0xc2,0xd9,0xbe,0xd0,0xfe,
            0x64,0xf3,0x24,0x5e,0x94,0x7d,0x54,0xcd,
            0x20,0xdc,0x58,0x98,0xcf,0x51,0x31,0x44,
            0x22,0xea,0x01,0xd4,0x0b,0x23,0xb2,0x45,
            0x7c,0x42,0xdf,0x3c,0xfb,0x0d,0x33,0x10,
            0xb8,0x49,0xb7,0xaa,0x0a,0x85,0xde,0xe7,
            0x6a,0xf1,0xac,0x31,0x31,0x1e,0x8c,0x4b
    };

static uint8_t digest [] = {
    0xE9,0x5F,0xB3,0xB1,0x9F,0xA4,0xDD,0x27,
    0xFE,0xAE,0xB3,0x33,0x40,0x80,0xCE,0x35,
    0xDF,0x3E,0x08,0xF1,0x6F,0x36,0xF3,0x24,
    0x0E,0xB0,0xB3,0x2F,0xAB,0xD0,0x90,0xCA,
    };

static uint8_t signature [] = {
    //DER INTEGER Format
    0x02,
        //Length
        0x20,
            0x39,0xA4,0x70,0xE9,0x32,0x30,0xF5,0x5F,
            0xA4,0xDF,0x8A,0x07,0x36,0x58,0x65,0xC6,
            0xE6,0x1B,0x07,0x51,0xFB,0xC6,0x16,0x05,
            0xEB,0xDF,0x56,0x6D,0xA9,0x50,0x3B,0x24,
    //DER INTEGER Format
    0x02,
        //Length
        0x1E,
            0x49,0x33,0x6C,0x07,0x2B,0xD0,0x40,0x20,
            0x0F,0xD4,0xE0,0x7E,0x67,0x66,0xC4,0xF5,
            0x7F,0x98,0xEC,0x38,0xB8,0xEF,0x44,0x8F,
            0x6A,0xE1,0xFD,0x1E,0x92,0xB4,
    };

/**
 * The below example demonstrates the verification of signature using
 * the public key provided by host.
 *
 * Example for #optiga_crypt_ecdsa_verify
 *
 */
optiga_lib_status_t example_optiga_crypt_ecdsa_verify(void)
{
    public_key_from_host_t public_key_details = {
                                                 public_key,
                                                 sizeof(public_key),
                                                 OPTIGA_ECC_NIST_P_256
                                                };

    optiga_lib_status_t return_status;

    do
    {

        return_status = optiga_crypt_ecdsa_verify (digest,
                                                   sizeof(digest),
                                                   signature,
                                                   sizeof(signature),
                                                   0, // 1 stands for OID in the public_key_details
                                                   &public_key_details);

        if(return_status != OPTIGA_LIB_SUCCESS)
        {
			//Signature verification failed.
            break;
        }

    } while(FALSE);

    return return_status;
}
```

# <a name="optiga_crypt_ecdh"></a>optiga_crypt_ecdh

* **Prototype**
```c
optiga_lib_status_t optiga_crypt_ecdh(optiga_key_id_t private_key,
                                      public_key_from_host_t * public_key,
                                      bool_t export_to_host,
                                      uint8_t * shared_secret);
```
* **Description:**     Calculates the shared secret based on input private key object ID and public key. Based on user request(export_to_host), the shared secret can either be exported to the host or be stored in the acquired session object ID.
 *
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `private_key`:      Object ID of the private key stored in OPTIGA. Possible values are from the `optiga_key_id_t `. Argument check for private_key is not done since OPTIGA will provide an error for invalid private_key.
	* `public_key`:       Pointer to the public key structure for shared secret generation with its properties, must not be NULL. Provide the inputs according to the structure type `public_key_from_host_t`
	* `export_to_host`:
		* `TRUE` (1): - Exports the generated shared secret to Host.
		* `FALSE` (0): - Stores the generated shared secret into the session object ID.
	* `shared_secret`:    Pointer to the shared secret buffer, only if **export_to_host** is TRUE. Otherwise supply NULL as input.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**
```c
// Peer public key details for the ECDH operation
static uint8_t peer_public_key [] = 
{
    //Bit string format
    0x03,
        //Remaining length
        0x42,
            //Unused bits
            0x00,
            //Compression format
            0x04,
            //Public Key
            0x94, 0x89, 0x2F, 0x09, 0xEA, 0x4E, 0xCA, 0xBC, 0x6A, 0x4E, 0xF2, 0x06, 0x36, 0x26, 0xE0, 0x5D, 
            0xE0, 0xD5, 0xF9, 0x77, 0xEA, 0xC3, 0xB2, 0x70, 0xAC, 0xE2, 0x19, 0x00, 0xF5, 0xDB, 0x56, 0xE7, 
            0x37, 0xBB, 0xBE, 0x46, 0xE4, 0x49, 0x76, 0x38, 0x25, 0xB5, 0xF8, 0x94, 0x74, 0x9E, 0x1A, 0xB6, 
            0x5A, 0xF1, 0x29, 0xD7, 0x3A, 0xB6, 0x9B, 0x80, 0xAC, 0xC5, 0xE1, 0xC3, 0x10, 0xF2, 0x16, 0xC6,             
};
static public_key_from_host_t peer_public_key_details =
{
    (uint8_t *)&peer_public_key,
    sizeof(peer_public_key),
    (uint8_t)OPTIGA_ECC_NIST_P_256,
};

/**
 * The below example demonstrates the generation of 
 * shared secret using #optiga_crypt_ecdh with a session based approach.
 *
 */
optiga_lib_status_t example_optiga_crypt_ecdh(void)
{
    optiga_lib_status_t return_status;
    optiga_key_id_t optiga_key_id;

    //To store the generated public key as part of Generate key pair
    uint8_t public_key [100];
    uint16_t public_key_length = sizeof(public_key);

    //To store the generated shared secret as part of ECDH
    uint8_t shared_secret [32];

    do
    {
        /**
         * Generate ECC Key pair - To use the private key with ECDH in the next step 
         *       - Use ECC NIST P 256 Curve
         *       - Specify the Key Usage as Key Agreement
         *       - Store the Private key with in OPTIGA Session
         *       - Export Public Key
         */
        optiga_key_id = OPTIGA_SESSION_ID_E100;
        return_status = optiga_crypt_ecc_generate_keypair(OPTIGA_ECC_NIST_P_256,
                                                          (uint8_t)OPTIGA_KEY_USAGE_KEY_AGREEMENT,
                                                          FALSE,
                                                          &optiga_key_id,
                                                          public_key,
                                                          &public_key_length);
        if (OPTIGA_LIB_SUCCESS != return_status)
        {
			// Key pair generation failed
            break;
        }


        /**
         * Perform ECDH using the Peer Public key
         *       - Use ECC NIST P 256 Curve
         *       - Provide the peer public key details
         *       - Export the generated shared secret with protected I2C communication
         */
        return_status = optiga_crypt_ecdh(optiga_key_id,
                                          &peer_public_key_details, 
                                          TRUE, 
                                          shared_secret);
        if (OPTIGA_LIB_SUCCESS != return_status)
        {
			//ECDH Operation failed.
            break;
        }


    } while(FALSE);

    return return_status;
}
```

# <a name="optiga_crypt_tls_prf_sha256"></a>optiga_crypt_tls_prf_sha256

* **Prototype**
```c
optiga_lib_status_t optiga_crypt_tls_prf_sha256(uint16_t secret,
                                                uint8_t * label,
                                                uint16_t label_length,
                                                uint8_t * seed,
                                                uint16_t seed_length,
                                                uint16_t derived_key_length,
                                                bool_t export_to_host,
                                                uint8_t * derived_key);
```
* **Description:**     Derives a key using the secret stored in OPTIGA. Derives a key using the secret stored in OPTIGA. Provides the options to store the derived key into OPTIGA session context or export to the host. At present, the minimum length of the output derived key is 16.
* **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
* **Arguments:**
	* `secret`:      Object ID of the secret stored in OPTIGA.
		* `OPTIGA_KEY_ID_SESSION_BASED`: from `optiga_key_id_t`, indicates the secret is available in the session context
		* or any OPTIGA data object ID(16 bit OID) which holds the secret. (available from FW versions >= 1.40.1118)
	* `label`:       Not applicable.
	* `label_length`:  Not applicable.
	* `seed`:  Valid pointer to the seed, must not be NULL.
	* `seed_length`:    Length of the seed.
	* `derived_key_length`:    Length of derived key.
	* `export_to_host`:              
		* `TRUE` (1): - Exports the derived key to Host.
		* `FALSE` (0): - Stores the derived key into the session object ID.
	* `derived_key`:    Pointer to the valid buffer with a minimum size of derived_key_length, in case of exporting the key to host(**export_to_host= TRUE**). Otherwise set to NULL.
* **Returns:** 
	* `0x0000` in case of success (`OPTIGA_LIB_SUCCESS`)
	* `0xffff` in case of failure (`OPTIGA_LIB_ERROR`)
* **Example:**
See [example_optiga_crypt_tls_prf_sha256.c](https://github.com/Infineon/optiga-trust-x/edit/master/examples/optiga/example_optiga_crypt_tls_prf_sha256.c)
If the last three bytes of the Coprocess UID of your chip contains values larger than 0x10 0x48, you can make use of the PRF from the arbitrary data object using the following example:
```c	See [example_optiga_crypt_tls_prf_sha256.c](https://github.com/Infineon/optiga-trust-x/edit/master/examples/optiga/example_optiga_crypt_tls_prf_sha256.c)
optiga_lib_status_t example_optiga_crypt_tls_prf_sha256(void)	
{	
    uint8_t label [] = "Firmware update";	
    uint8_t coprocessor_uid[27];	
    uint16_t coprocessor_uid_len = sizeof(coprocessor_uid);	
     uint8_t random_seed [] = {	
        0x61, 0xC7, 0xDE, 0xF9, 0x0F, 0xD5, 0xCD, 0x7A, 	
        0x8B, 0x7A, 0x36, 0x41, 0x04, 0xE0, 0x0D, 0x82, 	
        0x38, 0x46, 0xBF, 0xB7, 0x70, 0xEE, 0xBF, 0x8F, 	
        0x40, 0x25, 0x2E, 0x0A, 0x21, 0x42, 0xAF, 0x9C,	
    };	
     // Secret to be written to data object which will be	
    // later used as part of TLS PRF SHA256 key derivation	
    uint8_t secret_to_be_written [] = {	
        0xBF, 0xB7, 0x70, 0xEE, 0xBF, 0x8F, 0x61, 0xC7, 	
        0x04, 0xE0, 0x0D, 0x82, 0x8B, 0x7A, 0x36, 0x41,  	
        0xD5, 0xCD, 0x7A, 0x38, 0x46, 0xDE, 0xF9, 0x0F,  	
        0x21, 0x42, 0x40, 0x25, 0x0A, 0xAF, 0x9C, 0x2E, 	
    };	
     uint8_t decryption_key [16] = {0};	
     optiga_lib_status_t return_status;	
     do	
    {	
         /* 0. FW version before 1.40.1118 doesn't support derive key	
         *    function from an arbitrary OID, only from session OID	
        */	
        return_status = optiga_util_read_data(eCOPROCESSOR_UID,	
                                              0x00,	
                                              coprocessor_uid,	
                                              &coprocessor_uid_len);	
         if ((coprocessor_uid[26] < 11) || (coprocessor_uid[27] < 18))	
        {	
        	/* This example can't work with this firmware, you need	
        	 * to populate and use session OID instead	
        	 */	
        	return_status = OPTIGA_LIB_SUCCESS;	
        	break;	
        }	
         /* 1. Write the shared secret to the Arbitrary data object F1D0	
        *       - This is typically a one time activity and	
        *       - use the this OID as input secret to derive keys further	
        */	
        return_status = optiga_util_write_data(0xF1D0,	
                                               OPTIGA_UTIL_ERASE_AND_WRITE,	
                                               0x00,	
                                               secret_to_be_written,	
                                               sizeof(secret_to_be_written));	
         if(OPTIGA_LIB_SUCCESS != return_status)	
        {	
        	//Write to data object is failed.	
            break;	
        }	
         /**	
         * Derive key (e.g. decryption key) using optiga_crypt_tls_prf_sha256 with I2C communication.	
         *       - Use shared secret from F1D0 data object	
         */	
         return_status = optiga_crypt_tls_prf_sha256(0xF1D0, /* Input secret OID */	
                                                    label,	
                                                    sizeof(label),	
                                                    random_seed,	
                                                    sizeof(random_seed),	
                                                    sizeof(decryption_key),	
                                                    TRUE,	
                                                    decryption_key);	
         if(OPTIGA_LIB_SUCCESS != return_status)	
        {	
			//Derive key operation failed.	
            break;	
        }	
     } while(FALSE);	
     return return_status;	
}	
```