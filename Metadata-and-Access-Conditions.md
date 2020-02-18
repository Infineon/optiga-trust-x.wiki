# About metadata
Trust X provides storage slots for several data objects.
These data objects can store secret keys, public-key certificates, or general-purpose data.
Access conditions must be fulfilled to access or use a data object.

![](https://github.com/Infineon/Assets/blob/master/Pictures/optiga_trust_x_ac_metadata.png)

Attention: General Purpose Data 2 "bottom right" with id 0xF1E2 should be **0xF1E1** (correct).

## Access types

There are four access types:
- **RD**: reading a data or key object by an external command; e.g., [`optiga_util_read_data()`](https://github.com/Infineon/optiga-trust-x/wiki/Trust-X-Util-API#optiga_util_read_data)
- **CHA**: changing (writing or flushing) a data or key object by an external command; e.g., [`optiga_util_write_data()`](https://github.com/Infineon/optiga-trust-x/wiki/Trust-X-Util-API#optiga_util_write_data)
- **DEL**: deleting a data or key object by an external command (for Trust X1, there is currently no such command available)
- **EXE**: utilizing a data or key object implicitly by executing a complex command; e.g., [`optiga_crypt_ecdsa_sign()`](https://github.com/Infineon/optiga-trust-x/wiki/Trust-X-Crypt-API#optiga_crypt_ecdsa_sign) or [`optiga_crypt_ecc_generate_keypair()`](https://github.com/Infineon/optiga-trust-x/wiki/Trust-X-Crypt-API#optiga_crypt_ecc_generate_keypair).

## Access conditions

- **ALW** = 0x00 (1 B): the action is always possible and can be performed without restrictions
- **NEV** = 0xFF (1 B): the action is never possible and can only be performed internally
- **LcsG(X) = 0x70 (1 B) | qualifier (1 B) | reference (1 B)**: the action is only possible in case the **global** life cycle status meets the condition given by qualifier and reference.
- **LcsA(X) = 0xE0 (1 B) | qualifier (1 B) | reference (1 B)**: the action is only possible in case the **application** life cycle status meets the condition given by qualifier and reference.
- **LcsO(X) = 0xE1 (1 B) | qualifier (1 B) | reference (1 B)**: the action is only possible in case the **data** object life cycle status meets the condition given by qualifier and reference.

### Qualifiers

| Operator     | Symbol     | Value (1 B) |
|--------------|------------|-------------|
| equal        | **==**      |        0xFA |
| greater than | **>**        |        0xFB |
| less than    | **<**        |        0xFC |
| logical and  | **&&**       |        0xFD |
| logical or   | **\|\|** |        0xFE |


### Reference values for LcsG/LcsA/LcsO

```
 Bit                State desription
 7 6 5 4  3 2 1 0 
 0 0 0 0  x x x x   RFU
 0 0 0 0  0 0 0 1   Creation state "cr" = 0x01
 0 0 0 0  0 0 1 1   Initialization "in" = 0x03
 0 0 0 0  0 1 1 1   Operational    "op" = 0x07
 0 0 0 0  1 1 1 1   Termination    "te" = 0x0F
```

### Metadata associated with data and key objects

<table class="tg">
  <tr>
    <th class="tg-fymr" rowspan="2">Tag</th>
    <th class="tg-fymr" rowspan="2">Structure definition</th>
    <th class="tg-fymr" colspan="4">Access Conditions (ACs)</th>
  </tr>
  <tr>
    <th class="tg-fymr">Change (CHA)</th>
    <th class="tg-fymr">Delete (DEL)</th>
    <th class="tg-fymr">Read (RD)</th>
    <th class="tg-fymr">Default LcsO</th>
  </tr>
  <tr>
    <td class="tg-0pky">0x20</td>
    <td class="tg-0pky">Metadata constructed TLV-Object</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">0xC0</td>
    <td class="tg-0pky">Life Cycle State of the data object (LcsO)</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xC4 </td>
    <td class="tg-0pky">Max. size of the data object</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xC5 </td>
    <td class="tg-0pky">Used size of the data object</td>
    <td class="tg-0pky">Auto<sup>1</sup></td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xD0 </td>
    <td class="tg-0pky">Change Access Condition descriptor</td>
    <td class="tg-0pky">LcsO < op</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xD1 </td>
    <td class="tg-0pky">Read Access Condition descriptor</td>
    <td class="tg-0pky">LcsO < op</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xD2 </td>
    <td class="tg-0pky">Delete Access Condition descriptor</td>
    <td class="tg-0pky">LcsO < op</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xE0 </td>
    <td class="tg-0pky">Algorithm associated with key container</td>
    <td class="tg-0pky">Auto<sup>2</sup></td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
  <tr>
    <td class="tg-0pky">0xE1 </td>
    <td class="tg-0pky">Key usage associated with key container</td>
    <td class="tg-0pky">LcsO < op</td>
    <td class="tg-0pky">NEV</td>
    <td class="tg-0pky">ALW</td>
    <td class="tg-0pky">N.A.</td>
  </tr>
</table>

<sup>1</sup> If the used size is present

<sup>2</sup> As part of the key generation this tag will be updated automatically

### Example

```
20 11 c0 01 01 c4 01 64 c5 01 64 d0 03 e1 fc 04 d1 01 00
20 11                                                      Metadata constructed TLV object; max metadata size is 0x11 = 17 bytes
      c0 01 01                                             LcsO (object life cycle) = creation (cr)
               c4 01 64                                    max size of the data object is 0x64 = 100 bytes
                        c5 01 64                           used size of the data object 0x64 = 100 bytes
                                 d0 03 e1 fc 04            Change access condition descriptor; 
                                                             LcsO [e1] < [fc] 4 [value] == "object can only be changed if if creation or init state"
                                                             (that is LcsO is either initialization (in) or creation (cr) state)
                                                d1 01 00   read access condition; always (ALW)
```
### Use-case

Lets assume you want to store a secret key inside of an object. So you set the following access rules:<br/>
RD = NEV | CHA = LcsO < Op | EXE = ALW <br/>
Let us assume the LcsO of this object is operation. In human language the access rules above would translate into following: Read access is never permitted. You can always execute "EXE" and use the key internally with OPTIGA Trust X.
Since LcsO is operational you cannot change this object.

Be aware that in case that the LcsO of this object is creational you can still modify the access rules to this object. Which means, that anybody heaving physical access to the device could change the Read access permission from NEV to ALW.
This is documented in table in [section](#metadata-associated-with-data-and-key-objects). The metadata of an object follows access rules as well, which are statically depended on the LcsO of the object.
