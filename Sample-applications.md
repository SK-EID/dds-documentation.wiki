## PHP sample application for signing

This library enables using DigiDocService from PHP applications without sending datafile contents to the Service. DDOC/BDOC TM container is transformed to hashcode format before sending it to the service. Read more about DigiDocService hashcode format in [DigiDocService specification](http://sk-eid.github.io/dds-documentation/) chapter Hashcode. NB! Library do not support BDOC TS / ASiC-E!

* The new library is downloadable [here](https://demo.sk.ee/sample/dds-hashcode/dds-hashcode-1.1.5.tar.gz) (ver 1.1.5)

* Sample application you can find [here](https://demo.sk.ee/sample/dds-hashcode/)

The download package includes documentation and sample application of the PHP hashcode library. It is created to demonstrate the ability of DigiDocService to add signature (with ID-card and Mobiil-ID), remove signature, add datafile, remove datafile and do verification of a document without actual datafiles. For configuring details, please read example /_README.txt file in the download package.

In order to test the sample application, the signature certificate of a real ID-card or a test ID-card should be registered in the [TEST service database](https://demo.sk.ee/upload_cert/). To do this the certificate should first be saved from the ID-card to your computer with the help of the DigiDoc4 and then uploaded to the testing environment in the .pem format.

Also possible to use with live Mobile-ID. In order to do so you need to upload your mobile-ID certificates to [TEST service database](https://demo.sk.ee/MIDCertsReg/).

## Release Notes

## v. 1.1.5 
21.02.2019
* hwcrypto.js library upgraded to the version 0.0.11 (DDS-2326)

## v. 1.1.3 

11.08.2015
* Fixed the issue where during signing DDOC format disappeared element xmlns from DataFile tag (DDS-1804)
* In DDOC format the length of the rows of the datafile in base64 is 64-symbols (DDS-1805)

## v. 1.1.2 
19.06.2015
* Fixed bug that caused changing signatures invalid when DigiDoc container contained unusual presentation of datafile (for example missing line breaks in base64 content) (DDS-1771)
* hwcrypto.js library upgraded to the version 0.0.10
* Code and application building restructured

## v. 1.1.0 
27.03.2015
* [hwcrypto.js](https://github.com/hwcrypto/hwcrypto.js/wiki/ModernAPI) component is used instead of old idCard.js. Now signing with smart card works also Chrome 42 and newer versions.

## v. 1.0.0 
02.12.2014
* Updated the documentation
* Added DIGIDOC-XML 1.1 ja DIGIDOC XML 1.2 files