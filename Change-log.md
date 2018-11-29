


|Version	|Published	|Changelog|
|:--------------|:--------------|:-----|
| 3.11.6 | 04.07.2018   | * Improved GetMobileCertificate method: <br> ** When user's Mobile-ID certificates are expired then GetMobileCertificate method returns SOAP fault code 305; <br> ** When user have only certificates issued by SK and they are revoked, then GetMobileCertificate SOAP fault code 302 is returned (DDS-2482) <br> * In case when user don't have certificates with requested key type, GetMobileCertificate is now returning SOAP fault with code 105 (DDS-2437) <br> * Bugfix: GetMobileHashStatus method didn’t return correct status code in case when transaction expired and WaitSignature=true mode was used (DDS-2445) <br> * Internal improvements in Mobile-ID certificate search algorithm (DDS-2425 ,DDS-2444, DDS-2440) <br> * Internal improvements in monitoring interface(DDS-2454, DDS-2448, DDS-2423) <br> * Internal improvements of the administration interface (DDS-2449)|

* In brackets are the references to the SK internal task identifiers related to the change

DigiDocService release notes for older versions is available [here](https://www.id.ee/?lang=en&id=36458) 
