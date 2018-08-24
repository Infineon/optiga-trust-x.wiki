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
	```
	optiga_lib_status_t optiga_util_open_application(optiga_comms_t* p_comms);
	```
  * **Description:**  Initializes the communication with OPTIGA for the given instance.
  * **Arguments:**
	* `p_comms`:  Pointer to the communication parameters initialised before
  * **Returns:** 
    * `OPTIGA_LIB_SUCCESS` in case of success
    * `OPTIGA_LIB_ERROR` Error during function execurition
    * `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.(Refer Solution Reference Manual)
  * **Example:**
  ```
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
