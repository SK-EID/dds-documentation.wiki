Starting from spring 2018 (March 8th the earliest) SK ID Solutions will be the partner for Lithuanian mobile operators in providing Mobile-ID service. For a limited period there will be two different Mobile-IDs available on the market: current service issued by RC and new Mobile-ID issued by SK. SK is able to support new and old solution in parallel.

* All e-services currently using SK [DigIDocService SOAP API](http://sk-eid.github.io/dds-documentation/#sk-id-solutions-as-digidocservice-specification) should test the compatibility with new solution and new end-user certificate profile. 
* To support new Lithuanian Mobile-ID, all trust service providers (TSP) should use the solution provided by SK.

To support Mobile-ID solutions provided by SK you can find all information [here](https://github.com/SK-EID/dds-documentation/wiki)

incl:
* DigiDocService [specification](http://sk-eid.github.io/dds-documentation/)
* DEMO environment [parameters](https://github.com/SK-EID/dds-documentation/wiki/Technical-parameters) (ie URL)
* [Test numbers](https://github.com/SK-EID/dds-documentation/wiki/Test-number-for-automated-testing-in-DEMO) to use in DEMO or instruction how to use your real SIM card

The usage of DEMO services is free of charge.  

**NB!** SK has a plan to launch new Mobile-ID API soon and migrate all TSPs and e-services providers to new Mobile-ID REST API by the end of Q1 2019 earliest. This will be communicated separately. But please take it into account when planning changes in your infrastructure in 2018. REST API also supports new and old Lithuanian Mobile-ID and also Estonian Mobile-ID. The new Mobile-ID REST API will be in production by the end of Q2 2018. 
Information about REST API is available [here](https://github.com/SK-EID/MID/wiki), you can already now test the new API and provide your feedback.

**Changes in Mobile-ID and in end-user certificates**

Mobile-ID provided by SK meets the requirements for qualified electronic signature. A qualified electronic signature has the equivalent legal effect of a handwritten signature.

Mobile-ID contains related Qualified Electronic Signature Creation Device (SIM-card) and two pairs of certificates. These certificates facilitate electronic signatures and electronic identification of natural persons. 

The certificates are issued in pairs: each Mobile-ID contains **two pairs of certificates** consisting of the authentication certificate and the qualified electronic signature certificate and their corresponding private keys. Each private key is protected by activation data (PIN code). The PIN1 code is the same for both authentication certificates and PIN 2 code is the same for both signature certificates. 
One key pair uses RSA 2048 algorithm is in accordance with RFC 4055 and the other key pair uses ECC algorithm NIST P-256 created in accordance with RFC 5480.

* Certificates are issued by EID-SK 2016. EID-SK 2016 is issued by Root certificate EE Certification Centre Root CA. Both certificates are available from the SK repository - https://www.sk.ee/en/repository/certs/.
 
* Example of end-user's certificate's Subject Distinguished Name:

_C = LT_

_CN = BUTKUS,MINDAUGAS,PNOLT-37101010033_

_GN = MINDUGAS_

_SN = BUTKUS_

_serialNumber = PNOLT-37101010033_

Serial Number (S) is certificate holder's personal identity code as specified in clause 5.1.3 of ETSI EN 319 412-1.

* There is no O and OU fields in the Subject.

* There is no CRL available for Mobile-ID certificates. To obtain the status info of the certificates you should use Online Certificate Status Protocol (OCSP).

Although for each end-user has generated 2 pair of certificates, the recommendation is always use ECC (Elliptic Curve Cryptography) certificates. There are some known limitations for ECC certificates ie old .DDOC signature format, or .ADOC signature do not support ECC.

**Support**

If you have any technical questions please contact support@sk.ee

**Pricing**
* The usage of DigiDocService API is part of the Validity Confirmation Service and provided according to General Terms of Subscriber Agreement - https://sk.ee/upload/files/General_Terms_of_Subscriber_Agreement_3_0.pdf. The price list is available https://www.sk.ee/en/services/pricelist/certificate-validation-services
* The Mobile-ID REST API will be a new service and will have a separate price list which will be introduced soon.

**Production access**

Production access could be requested [www.sk.ee](https://sk.ee/en/services/validity-confirmation-services/?service/validity_confirmation).

**Sales**

Business related questions please contact our sales team: sales@sk.ee