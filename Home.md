## Hostcode strucuture
### Repository overview
The four folders in this repository are: 
1) **certifcates** - X.509 CA certificates used either to verify an End Device Certificate (stored inside OPTIGA™ Trust X) or used as an Trust Anchor CA stored by default inside a dedicated Trust Anchor certificate slot inside OPTIGA™ Trust X
    * **Infineon OPTIGA(TM) Trust X CA 101** - Certificate Authority certificate used to issue productive security chip samples
    * **OPTIGA_Trust_X_InfineonTestCA** - Certificate Authority certificate used to issue test security ship samples
2) **examples**
    * **optiga** - a collection of examples showing usage of various tool box functions of the security chip
    * **ecdsa_utils** - helping function to encode/decode ecdsa signatures to/from ASN.1 format
    * **mbedtls** - porting functions to offload crypto operation onto the security chip for mbedTLS (compatible with versions >= 2.7)
3) **optiga** - core library, find more in the [Hostcode architecture](#hostcode_architecture) section
4) **pal** - Supported Platform Abstraction Layer implementation. See [Porting guide](#porting_guide)

### <a name="hostcode_architecture"></a>Hostcode architecture

![hostcode architecture](https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_stack_generic.jpg)

### Supported Host MCUs (PALs)
You might find a list of supported Platfroms [here](https://github.com/Infineon/optiga-trust-x/tree/master/pal). These are:
* Espressif ESP32 with Amazon freeRTOS
* Espressif ESP32 with freeRTOS
* Nordic NRF52
* Raspberry Pi (Embedded Linux)
* Infineon XMC microcontrollers

### Hostcode architecture with mapped sources/headers
The figure uses relative to <repo_root>/optiga/ paths

![hostcode architecture mapped](https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_stack_generic_mapped.jpg)

See [OPTIGA Crypt API](https://github.com/Infineon/optiga-trust-x/wiki/OPTIGA-Crypt-API) and [OPTIGA Util API](https://github.com/Infineon/optiga-trust-x/wiki/OPTIGA-Util-API) to know more about optiga_crypt and optiga_util modules