Your can also use your real Mobile-ID in DEMO environment when You previously register the real Mobile-ID certificates in the TEST service database at https://demo.sk.ee/MIDCertsReg/

The other option is to use phone numbers and personal idenity codes listed below to test applications with Mobile-ID support (authentication or digital signing) - no need for real phone or SIM-card. Use these phone numbers to get different responses from the service, depending on the usage situation.

## Test numbers for automated testing
|  phoneNumber | National Identity Number | C | Certificate Data | Issuer | Description | Expected result | 
|---|---|---|---|---|---|---|
| +37000000766 | 60001019906 | LT | SERIALNUMBER = PNOLT-60001019906, G = MARY ÄNN, SN = O’CONNEŽ-ŠUSLIK TESTNUMBER | CN = TEST of EID-SK 2016 | 2 certificate pairs. ECC prime 256v1 and 2K RSA. For auhentication and signing BDOC ECC prime 256v1 key set is used and for signing DDOC files RSA 2048 key set | MobileAuthenticate: status OK, GetMobileAuthenticateStatus: status USER_AUTHENTICATED, async delay 7sec |
| +37000000366 | 60001019928 | LT |  |  |  | NOT_MID_CLIENT (NOT_ACTIVE) |
| +37000000266 | 60001019939 | LT |  |  |  | NOT_MID_CLIENT (REVOKED) |
| +37007110066 | 60001019947 | LT |  |  |  | DELIVERY_ERROR |
| +37001100266 | 60001019950 | LT |  |  |  | USER_CANCELLED |
| +37000000666 | 60001019961 | LT |  |  |  | SIGNATURE_HASH_MISMATCH |
| +37001200266 | 60001019972 | LT |  |  |  | SIM_ERROR |
| +37013100266 | 60001019983 | LT |  |  |  | PHONE_ABSENT |