Your can also use your real Mobile-ID in DEMO environment when You previously register the real Mobile-ID certificates in the TEST service database at https://demo.sk.ee/MIDCertsReg/

The other option is to use phone numbers and personal idenity codes listed below to test applications with Mobile-ID support (authentication or digital signing) - no need for real phone or SIM-card. Use these phone numbers to get different responses from the service, depending on the usage situation.

* Certificates related to EE test-numbers are issued from TEST of ESTEID-SK 2015 certification authority (CA) and LT test-numbers are issued by TEST of EID-SK 2016.

* Certificate Data for EE test-numbers (serial number is different for each number)<br>
SERIALNUMBER = 60001019906<br>
G = MARY ÄNN<br>
SN = O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
CN = O’CONNEŽ-ŠUSLIK TESTNUMBER,MARY ÄNN,60001019906<br>
* Certificate Data for LT test-numbers (serial number is different for each number)<br>
SERIALNUMBER = PNOLT-60001019906<br>
G = MARY ÄNN<br>
SN = O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
CN = O’CONNEŽ-ŠUSLIK TESTNUMBER,MARY ÄNN,PNOLT-60001019906<br>


* OCSP response is signed with TEST of SK OCSP RESPONDER 2011 certificate except TEST of EID-SK 2016 is signed with TEST of EID-SK 2016 SK OCSP RESPONDER 2018 certificate

:heavy_exclamation_mark: LT Phone no has changed:heavy_exclamation_mark:
## Test numbers for automated testing
|  Phone No | Person's ID | C | Description | Expected result | 
|---|---|---|---|---|
| +37200000766<br>+37060000666 | 60001019906<br>50001018865 | EE<br>LT | 2 certificate pairs. ECC prime 256v1 and 2K RSA. For auhentication and signing BDOC ECC prime 256v1 key set is used and for signing DDOC files RSA 2048 key set | OK, async delay 7sec |
| +37200000566|60001018800 | EE | Certificates with new profile (serialNumber contains PNOEE prefix). <br>Removed O and OU fields from subject. <br>New Mobile-ID certificate profile will be active from 19.06.2019 | OK, async delay 5sec |
| +37200000366<br>+37060000366| 60001019928<br>50001018821 | EE<br>LT |  Mobile-ID is not activated | errorcode 303|
| +37200000266<br>+37060000266| 60001019939<br>50001018832 | EE<br>LT |  Mobile-ID user certificates are revoked or suspended | errorcode 302 |
| +37207110066<br>+37067110066| 60001019947<br>50001018843 | EE<br>LT |  Sending authentication request to phone failed | SENDING_ERROR |
| +37201100266<br>+37061100266| 60001019950<br>50001018854 | EE<br>LT |  User cancelled authentication | USER_CANCEL |
| +37200000666<br>+37060000766| 60001019961<br>50001018800 | EE<br>LT |  Created signature is not valid | NOT_VALID |
| +37201200266<br>+37061200266| 60001019972<br>50001018876 | EE<br>LT |  SIM application error | SIM_ERROR |
| +37213100266<br>+37063100266| 60001019983<br>50001018887 | EE<br>LT |  Phone is not in coverage area | PHONE_ABSENT |
| +37066000266| 50001018908| LT |  User does not react  | EXPIRED_TRANSACTION |