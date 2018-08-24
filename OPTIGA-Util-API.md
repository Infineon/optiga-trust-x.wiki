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
        return_status = optiga_util_read_data(optiga_oid,
                                              offset,
                                              read_data_buffer,
                                              &bytes_to_read);

        if (OPTIGA_LIB_SUCCESS != return_status)
        {
            //Reading the data object failed.
            break;
        }
    } while(FALSE);

    return return_status;
}
  ```