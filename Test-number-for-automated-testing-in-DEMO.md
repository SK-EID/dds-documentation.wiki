Your can also use your real Mobile-ID in DEMO environment when You previously register the real Mobile-ID certificates in the TEST service database at https://demo.sk.ee/MIDCertsReg/

The other option is to use phone numbers and personal idenity codes listed below to test applications with Mobile-ID support (authentication or digital signing) - no need for real phone or SIM-card. Use these phone numbers to get different responses from the service, depending on the usage situation.

* Certificates related to EE test-numbers are issued from TEST of ESTEID-SK 2015 certification authority (CA) and LT test-numbers are issued by TEST of EID-SK 2016.

* OCSP response is signed with TEST of SK OCSP RESPONDER 2011 certificate. 

## Test numbers for automated testing
|  phoneNumber | National Identity Number | C | Certificate Data | Description | Expected result | 
|---|---|---|---|---|---|
| +37200000766 | 60001019906 | EE | SERIALNUMBER = 60001019906 G = MARY ÄNN SN = O’CONNEŽ-ŠUSLIK TESTNUMBER | 2 certificate pairs. ECC prime 256v1 and 2K RSA. For auhentication and signing BDOC ECC prime 256v1 key set is used and for signing DDOC files RSA 2048 key set | MobileAuthenticate: status OK, GetMobileAuthenticateStatus: status USER_AUTHENTICATED, async delay 7sec |
| +37000000766 | 60001019906 | LT | SERIALNUMBER = PNOLT-60001019906, G = MARY ÄNN, SN = O’CONNEŽ-ŠUSLIK TESTNUMBER | 2 certificate pairs. ECC prime 256v1 and 2K RSA. For auhentication and signing BDOC ECC prime 256v1 key set is used and for signing DDOC files RSA 2048 key set | MobileAuthenticate: status OK, GetMobileAuthenticateStatus: status USER_AUTHENTICATED, async delay 7sec |
| +37000000366 | 60001019928 | LT |  | Mobile-ID is not activated | errorcode 303|
| +37000000266 | 60001019939 | LT |  | Mobile-ID user certificates are revoked or suspended | errorcode 302 |
| +37007110066 | 60001019947 | LT |  | Sending authentication request to phone failed | SENDING_ERROR |
| +37001100266 | 60001019950 | LT |  | User cancelled authentication | USER_CANCEL |
| +37000000666 | 60001019961 | LT |  | Service techical error | INTERNAL_ERROR |
| +37001200266 | 60001019972 | LT |  | SIM application error | SIM_ERROR |
| +37013100266 | 60001019983 | LT |  | Phone is not in coverage area | PHONE_ABSENT |