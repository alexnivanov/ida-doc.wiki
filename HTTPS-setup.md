Use the following commands to generate to new keystone **i-da.me.jks** (user keystore password from prod.conf)

```bash
keytool -import -trustcacerts -alias AddTrustExternalCARoot -file AddTrustExternalCARoot.crt -keystore i-da.me.jks -sigalg SHA1withRSA
keytool -import -trustcacerts -alias COMODORSAAddTrustCA -file COMODORSAAddTrustCA.crt -keystore i-da.me.jks --sigalg SHA1withRSA
keytool -import -trustcacerts -alias COMODORSADomainValidationSecureServerCA -file COMODORSADomainValidationSecureServerCA.crt -keystore i-da.me.jks -sigalg SHA1withRSA
keytool -import -trustcacerts -alias i-da.me -file i-da_me.crt -keystore i-da.me.jks -sigalg SHA1withRSA
```