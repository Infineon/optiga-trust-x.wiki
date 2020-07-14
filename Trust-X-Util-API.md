[tocstart]: # (toc start)
  * optiga_util.h
    * [optiga_util_open_application](#optiga_util_open_application)
    * [optiga_util_read_data](#optiga_util_read_data)
    * [optiga_util_read_metadata](#optiga_util_read_metadata)
    * [optiga_util_write_data](#optiga_util_write_data)
    * [optiga_util_write_metadata](#optiga_util_write_metadata)

[tocend]: # (toc end)

# <a name="optiga_util_open_application"></a>optiga_util_open_application

  * **Prototype**
	```c
	optiga_lib_status_t optiga_util_open_application(optiga_comms_t* p_comms);
	```
  * **Description:**  Initializes the communication with OPTIGA for the given instance.
  * **Arguments:**
	* `p_comms`:  Pointer to the communication parameters initialised before
  * **Returns:** 
    * `OPTIGA_LIB_SUCCESS` In case of success
    * `OPTIGA_LIB_ERROR` Error during function execurition
    * `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.(Refer Solution Reference Manual)
  * **Example:**
  ```c
  optiga_comms_t optiga_comms = {(void*)&ifx_i2c_context_0, NULL, NULL, 0};

  static int32_t optiga_init(void)
  {
      int32_t status = (int32_t) OPTIGA_LIB_ERROR;
 
      do
      {
          status = optiga_util_open_application(&optiga_comms);
          if(OPTIGA_LIB_SUCCESS != status)
          {
              break;
          }
 
          status = OPTIGA_LIB_SUCCESS;
      } while(0);
 
      return status;
 }
  ```

# <a name="optiga_util_read_data"></a>optiga_util_read_data

  * **Prototype**
    ```c
    optiga_lib_status_t optiga_util_read_data(uint16_t optiga_oid,
                                              uint16_t offset,
                                              uint8_t * buffer,
                                              uint16_t * bytes_to_read);
    ```
  * **Description:**  Retrieves the requested data that is stored from the user provided data object.
  * **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
  * **Arguments:**
    * `optiga_oid`:  OID of data object. It should be a valid data object, otherwise OPTIGA returns an error.
    * `offset`:  Offset from within data object. It must be valid offset from within data object, otherwise OPTIGA returns an error.
    * `buffer`:  Valid pointer to the buffer to which data is read.
    * `bytes_to_read`:  Valid pointer to the length of data to be read from data object. When the data is successfully retrieved, it is updated with actual data length retrieved
  * **Notes:** 
    * Error codes from lower layers will be returned as it is.
    * The maximum value of the **\*bytes_to_read** parameter is size of buffer **p_buffer**. In case the value is greater than buffer size, memory corruption can occur.
    * **\*bytes_to_read** parameter is set to 0, in case any errors occurs while retrieving the data. initially contains the value of the user provided data length to be read. When the data is successfully retrieved, this value is updated with actual data length retrieved. In case of any errors, the value is set to 0.
    * Keep in mind, that the actual DER encoded certificate starts from the 9th byte (offest = 9). While the certificate is prepended with identiy and length tags (see Solution Reference Manual)
  * **Returns:** 
    * `OPTIGA_LIB_SUCCESS` In case of success
    * `OPTIGA_LIB_ERROR` Error during function execurition
    * `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.(Refer Solution Reference Manual)
  * **Example:**
  ```c
optiga_lib_status_t example_optiga_util_read_data(void)
{
    uint16_t offset, bytes_to_read;
    uint16_t optiga_oid;
    uint8_t read_data_buffer[1024];

    optiga_lib_status_t return_status;

    do
    {
        //Read device end entity certificate from OPTIGA
        optiga_oid = eDEVICE_PUBKEY_CERT_IFX;
        offset = 0x00;
        bytes_to_read = sizeof(read_data_buffer);

        /**
         * 1. Read data from a data object (e.g. certificate data object)
         *    using optiga_util_read_data.
         */
        return_status = optiga_util_read_data(optiga_oid, offset, read_data_buffer, &bytes_to_read);

        if (OPTIGA_LIB_SUCCESS != return_status)
        {
            //Reading the data object failed.
            break;
        }
    } while(FALSE);

    return return_status;
}
  ```

# <a name="optiga_util_read_metadata"></a>optiga_util_read_metadata

  * **Prototype**
    ```c
    optiga_lib_status_t optiga_util_read_metadata(uint16_t optiga_oid,
                                                  uint8_t * buffer,
                                                  uint16_t * bytes_to_read);
    ```
  * **Description:**  Reads the metadata of the user provided data object.
  * **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
  * **Arguments:**
    * `optiga_oid`:  OID of data object. It should be a valid data object, otherwise OPTIGA returns an error.
    * `buffer`:  Valid pointer to the buffer to which metadata is read
    * `bytes_to_read`:  Valid pointer to the length of metadata to be read from data object, when the metadata is successfully retrieved, it is updated with actual metadata length retrieved
  * **Notes:** 
    * Error codes from lower layers will be returned as it is.
    * The metadata returned will be in TLV format.
    * The maximum value of the **\*bytes_to_read** parameter is size of buffer **p_buffer**. In case the value is greater than buffer size, memory corruption can occur.
  * **Returns:** 
    * `OPTIGA_LIB_SUCCESS` In case of success
    * `OPTIGA_LIB_ERROR` Error during function execurition
    * `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.(Refer Solution Reference Manual)
  * **Example:**
  ```c
optiga_lib_status_t example_optiga_util_read_metadata(void)
{
    uint16_t bytes_to_read;
    uint16_t optiga_oid;
    uint8_t read_data_buffer[1024];

    optiga_lib_status_t return_status;

    do
    {
        //Read device end entity certificate from OPTIGA
        optiga_oid = eDEVICE_PUBKEY_CERT_IFX;
        bytes_to_read = sizeof(read_data_buffer);

        /**
         * Read metadata of a data object (e.g. certificate data object E0E0)
         * using optiga_util_read_data.
         */
        optiga_oid = eDEVICE_PUBKEY_CERT_IFX;
        bytes_to_read = sizeof(read_data_buffer);
        return_status = optiga_util_read_metadata(optiga_oid, read_data_buffer, &bytes_to_read);

        if (OPTIGA_LIB_SUCCESS != return_status)
        {
        	// Read metadate failed
            break;
        }

    } while(FALSE);

    return return_status;
}
  ```

# <a name="optiga_util_write_data"></a>optiga_util_write_data

  * **Prototype**
    ```c
    optiga_lib_status_t optiga_util_write_data(uint16_t optiga_oid, 
                                               uint8_t write_type, 
                                               uint16_t offset,
                                               uint8_t * buffer,
                                               uint16_t bytes_to_write);
    ```
  * **Description:**  Writes the data provided by the user into the specified data object.
  * **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
  * **Arguments:**
    * `optiga_oid`:  OID of data object. It should be a valid data object, otherwise OPTIGA returns an error.
    * `write_type`:  Type of the write operation. Can be OPTIGA_UTIL_ERASE_AND_WRITE or OPTIGA_UTIL_WRITE_ONLY
    * `offset`:  Offset from within data object. It must be valid offset from within data object, otherwise OPTIGA returns an error.
    * `buffer`:  Valid pointer to the buffer with user data to write.
    * `bytes_to_write`:  Length of data to be written.
  * **Notes:** 
    * Error codes from lower layers will be returned as it is.
    * The maximum value of the **bytes_to_write** parameter is size of buffer **p_buffer**. In case the value is greater than buffer size, incorrect values can get written into the data object in OPTIGA.
    * In case the write_type provided is other than **erase and write(0x00)** or **write only(0x40)**, the function returns #OPTIGA_UTIL_ERROR.
  * **Returns:** 
    * `OPTIGA_LIB_SUCCESS` In case of success
    * `OPTIGA_LIB_ERROR` Error during function execurition
    * `OPTIGA_CMD_ERROR_MEMORY_INSUFFICIENT` Length of the buffer to copy the metadata is less than actual length of metadata
    * `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.(Refer Solution Reference Manual)
  * **Example:**
  ```c
optiga_lib_status_t example_optiga_util_write_data(void)
{
    uint16_t optiga_oid;
    uint8_t offset;

    optiga_lib_status_t return_status;

    do
    {
        // Need to write something different, for instance current limitation
        optiga_oid = eCURRENT_LIMITATION;
        offset = 0x00;
        // Maximum Power, Minimum Power limitation
        uint8_t current_limit = 15;
        return_status = optiga_util_write_data(optiga_oid, OPTIGA_UTIL_WRITE_ONLY, offset, &current_limit, 1);

			if (OPTIGA_LIB_SUCCESS != return_status)
			{
				//writing data to a data object failed.
			}

			break;
    } while(FALSE);

    return return_status;
}
  ```

# <a name="optiga_util_write_metadata"></a>optiga_util_write_metadata

  * **Prototype**
    ```c
    optiga_lib_status_t optiga_util_write_metadata(uint16_t optiga_oid,
                                                   uint8_t * buffer,
                                                   uint8_t bytes_to_write);
    ```
  * **Description:**  Writes metadata for the user provided data object.
  * **Pre Conditions:**  The application on OPTIGA must be opened using #optiga_util_open_application before using this API.
  * **Arguments:**
    * `optiga_oid`:  OID of data object. It should be a valid data object, otherwise OPTIGA returns an error.
    * `buffer`:  Valid pointer to the buffer with metadata to write.
    * `bytes_to_write`:  Length of metadata to be written.
  * **Notes:** 
    * Error codes from lower layers will be returned as it is.
    * The maximum value of the **bytes_to_write** parameter is size of buffer **p_buffer**. In case the value is greater than buffer size, incorrect values can get written into the data object in OPTIGA.
    * The metadata to be written must be in TLV format.
  * **Returns:** 
    * `OPTIGA_LIB_SUCCESS` In case of success
    * `OPTIGA_LIB_ERROR` Error during function execurition
    * `OPTIGA_CMD_ERROR_MEMORY_INSUFFICIENT` Length of the buffer to copy the metadata is less than actual length of metadata
    * `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.(Refer Solution Reference Manual)
  * **Example:**
  ```c
/**
 * Sample metadata
 */
static uint8_t metadata [] = { 
    //Metadata tag in the data object
    0x20, 0x05,
        //Read tag in the metadata
        0xD1, 0x03, 
            //LcsO < Operation
            0xE1 , 0xFB, 0x03,  
};
optiga_lib_status_t example_optiga_util_write_metadata(void)
{
    uint16_t optiga_oid;
    uint8_t offset;

    optiga_lib_status_t return_status;

    do
    {
        /**
         *
         * Write metadata to Trust Anchor to a Trust Anchor object (e.g. E0E8)
         * using optiga_util_write_metadata.
         * 
         * Sample metadata: write "Read" access condition as LcsO < Operational
         *
         */
        return_status = optiga_util_write_metadata(0xE0E8, metadata, sizeof(metadata));

        if (OPTIGA_LIB_SUCCESS != return_status)
        {
			//writing metadata to a data object failed.
            break;
        }
    } while(FALSE);

    return return_status;
}
  ```