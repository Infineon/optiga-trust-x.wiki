<a name="top"></a>

## Application Notes

An application note which demonstrate the use cases can be found here:

1. On-Chip DTLS 1.2 with OPTIGA™ Trust X can be found [here](https://github.com/Infineon/onchipdtls-optiga-trust-x)
2. Off-Chip TLS 1.2 with OPTIGA™ Trust X by means of mbedTLS can be found [here](https://github.com/Infineon/mbedtlsdtls-optiga-trust-x)

## Datagramm Transport Layer Security Protocol (DTLS)

<a name="dtls_intro"></a>
### Introduction to DTLS
   [TLS](https://tools.ietf.org/html/rfc2246) is the most widely deployed protocol for securing network
   traffic.  It is widely used for protecting Web traffic and for e-mail
   protocols such as IMAP and POP.  The primary advantage
   of TLS is that it provides a transparent connection-oriented channel.
   Thus, it is easy to secure an application protocol by inserting TLS
   between the application layer and the transport layer.  However, TLS
   must run over a reliable transport channel -- typically [TCP](https://tools.ietf.org/html/rfc793).
   Therefore, it cannot be used to secure unreliable datagram traffic.

   An increasing number of application layer protocols have been
   designed that use UDP transport.  In particular, protocols such as
   the Session Initiation Protocol (SIP) and electronic gaming
   protocols are increasingly popular.  (Note that SIP can run over both
   TCP and UDP, but that there are situations in which [UDP](https://tools.ietf.org/html/rfc768) is
   preferable.)  Currently, designers of these applications are faced
   with a number of unsatisfactory choices.  First, they can use [IPsec](https://tools.ietf.org/html/rfc4301).  However, for a number of reasons detailed in [RFC5406](https://tools.ietf.org/html/rfc5406),
   this is only suitable for some applications.  Second, they can design
   a custom application layer security protocol.  Unfortunately,
   although application layer security protocols generally provide
   superior security properties (e.g., end-to-end security in the case
   of S/MIME), they typically require a large amount of effort to design
   -- in contrast to the relatively small amount of effort required to
   run the protocol over TLS.

   In many cases, the most desirable way to secure client/server
   applications would be to use TLS; however, the requirement for
   datagram semantics automatically prohibits use of TLS.  This memo
   describes a protocol for this purpose: Datagram Transport Layer
   Security (DTLS).  DTLS is deliberately designed to be as similar to
   TLS as possible, both to minimize new security invention and to
   maximize the amount of code and infrastructure reuse.

   [DTLS 1.0](https://tools.ietf.org/html/rfc4347) was originally defined as a delta from [TLS 1.1](https://tools.ietf.org/html/rfc4346).
   This document introduces a new version of DTLS, DTLS 1.2, which is
   defined as a series of deltas to [TLS 1.2](https://tools.ietf.org/html/rfc5246).  There is no DTLS
   1.1; that version number was skipped in order to harmonize version
   numbers with TLS.  This version also clarifies some confusing points
   in the DTLS 1.0 specification.

   Implementations that speak both DTLS 1.2 and DTLS 1.0 can
   interoperate with those that speak only DTLS 1.0 (using DTLS 1.0 of
   course), just as TLS 1.2 implementations can interoperate with
   previous versions of TLS (see Appendix E.1 of TLS 1.2 for details),
   with the exception that there is no DTLS version of SSLv2 or SSLv3,
   so backward compatibility issues for those protocols do not apply.

For more details about the protocol please refer to the standard ([RFC6347](https://tools.ietf.org/html/rfc6347)).

[Top](#top)

<a name="dtls_generic_flow"></a>
### Generic DTLS 1.2 handshake

The figure below depicts DTLS message flights for full Handshake.

```
   Client                                          Server
   ------                                          ------

   ClientHello             -------->                           Flight 1

                           <-------    HelloVerifyRequest      Flight 2

   ClientHello             -------->                           Flight 3

                                              ServerHello    \
                                             Certificate*     \
                                       ServerKeyExchange*      Flight 4
                                      CertificateRequest*     /
                           <--------      ServerHelloDone    /

   Certificate*                                              \
   ClientKeyExchange                                          \
   CertificateVerify*                                          Flight 5
   [ChangeCipherSpec]                                         /
   Finished                -------->                         /

                                       [ChangeCipherSpec]    \ Flight 6
                           <--------             Finished    /

```
<MessageType>* - optional
  
[Top](#top)

<a name="dtls_optiga_flow"></a>
### On-chip DTLS 1.2 with OPTIGA™ Trust X

Below you may find a sequence diagram for the DTLS Flights 1-3 supported by the OPTIGA™ Trust X

![On-chip DTLS](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_stack_onchipdtls.jpg)

### Off-chip TLS/DTLS 1.2 with OPTIGA™ Trust X Crypto Toolbox

In contrast to the on-chip DTLS support, the off-chip option allows user to run a custom TLS or DTLS implementation using crypto Toolbox feature of the OPTIGA™ Trust X.
Below you may find a sequence diagram for the DTLS supported by the OPTIGA™ Trust X Crypto Toolbox, but similarly it can be applied to a TLS handshake

The following functions are typically used:

1. ECDSA signature generation using either pre-installed certificate or newly generated private key
2. ECDSA signature verification
3. ECC key-pair generation
4. ECDH Shared Secret calculation
5. Random number generation

![Off-chip DTLS](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_stack_offchipdtls.jpg)

[Top](#top)