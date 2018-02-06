Starting from spring 2018 (March the earliest) SK ID Solutions will be the partner for Lithuanian mobile operators in providing Mobile-ID service. For a limited period there will be two different Mobile-IDs available on the market: current service issued by RC and new Mobile-ID issued by SK. SK is able to support new and old solution in parallel.

Mobile-ID provided by SK meets the requirements for qualified electronic signature. A qualified electronic signature has the equivalent legal effect of a handwritten signature.

Mobile-ID contains related Qualified Electronic Signature Creation Device (SIM-card) and two pairs of certificates. These certificates facilitate electronic signatures and electronic identification of natural persons. 

The certificates are issued in pairs: each Mobile-ID contains **two pairs of certificates** consisting of the authentication certificate and the qualified electronic signature certificate and their corresponding private keys. Each private key is protected by activation data (PIN code). The PIN1 code is the same for both authentication certificates and PIN 2 code is the same for both signature certificates. 
One key pair uses RSA 2048 algorithm is in accordance with RFC 4055 and the other key pair uses ECC algorithm NIST P-256 created in accordance with RFC 5480.


* To support new Lithuanian Mobile-ID, all trust service providers (TSP) should use the solution provided by SK.
* All e-services currently using SK [DigIDocService SOAP API](http://sk-eid.github.io/dds-documentation/#sk-id-solutions-as-digidocservice-specification) should test the compatibility.

Please plan your developments and testing in your information systems as soon as possible. 

**There are 2 options how to proceed:**
1. if you have not used SK' TSP services before we recommend the new Mobile-ID REST API; 
2. if you're already using SK’s TSP services you have 2 options: keep using DigiDocService SOAP API or start using the new Mobile-ID REST API.

SK has plan to migrate all TSPs and e-services providers to new REST API by the end of 2018 earliest. This will be communicated separately. But please take it into account when planning changes in your infrastructure in 2018. New Mobile-ID REST API is modern and easy. There are 3 methods: initiate authentication or signing and retrieve signing certificate. REST API also supports new and old Lithuanian Mobile-ID and also Estonian Mobile-ID. 

**Demo services**

Please use our demo environment to test the new REST API and also DigiDocService with new Lithuanian Mobile-ID. 
* Mobile-ID REST API https://tsp.demo.sk.ee/mid-api/
* DigiDocService https://tsp.demo.sk.ee (updated 01.02 - new Mobile-ID is not supported yet. Next update 09.02)

The usage of demo services is free of charge.  
You can use test numbers which is identical to production setup.

**Specifications**
* Mobile-ID REST API [specification](https://github.com/SK-EID/MID)
* Technical parameters available [here](https://github.com/SK-EID/MID/wiki/Environment-technical-parameters).
* DigiDocService SOAP API [specification](http://sk-eid.github.io/dds-documentation/)
* Technical parameters (link will be added)

**End-user certificates**

Certificates are issued by EID-SK 2016. EID-SK 2016 is issued by Root certificate EE Certification Centre Root CA. Both certificates are available from the SK repository - https://www.sk.ee/en/repository/certs/.
 
Example of end-user's certificate's Subject Distinguished Name:

_C = LT_

_CN = BUTKUS,MINDAUGAS,PNOLT-37101010033_

_GN = MINDUGAS_

_SN = BUTKUS_

_serialNumber = PNOLT-37101010033_

Serial Number (S) is certificate holder's personal identity code as specified in clause 5.1.3 of ETSI EN 319 412-1.

* There is no O and OU fields in the Subject.

* There is no CRL available for Mobile-ID certificates. To obtain the status info of the certificates you should use Online Certificate Status Protocol (OCSP).

Although for each end-user has generated 2 pair of certificates, the recommendation is always use ECC (Elliptic Curve Cryptography) certificates. There are some known limitations for ECC certificates ie old .DDOC signature format do not support ECC.

**Support**

If you have any technical questions please contact support@sk.ee

**Pricing**
* The usage of DigiDocService API is part of the Validity Confirmation Service and provided according to General Terms of Subscriber Agreement - https://sk.ee/upload/files/General_Terms_of_Subscriber_Agreement_3_0.pdf. The price list is available here https://www.sk.ee/en/services/pricelist/certificate-validation-services
* The Mobile-ID REST API will be a new service and will have a separate price list which will be introduced soon.

**Production**

Production access could be requested [www.sk.ee](www.sk.ee).

**Sales**

Business related questions please contact our sales team: sales@sk.ee