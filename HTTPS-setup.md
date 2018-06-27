## From support chat with Rosehosting (simple solution)

You can import the new certificate to the keystore using the following command:

`keytool -import -keystore <keystore_filename> -trustcacerts -file <certificate_filename>`

_Yeah I tried this one but it was saying alias already exist; did you import all the certs?_

You may need to import the intermediateCA file too:
`keytool -import -keystore i-da.me.jks -trustcacerts -file i-da_me/COMODORSAAddTrustCA.crt`

_Hmm you didn't do any alias just filename?_

The alias is not that important, you can use another alias.

_and what about domain alias?_

I added an alias 'i-da'.

`keytool -import -alias i-da -keystore i-da.me.jks -trustcacerts -file i-da_me/i-da_me.crt`

"3. Import Entity/Domain certificate -> keytool -import -trustcacerts -alias mykey -file yourDomainName.crt -keystore domain.keystore You should receive a message: Certificate reply was installed in keystore if successful. It should NOT match the output of Step 1 or 2 above. "

_Did you get this message "Certificate reply was installed in keystore if successful"?_

This is from your server:

```
[root@pognali ~]# keytool -import -alias i-da -keystore i-da.me.jks -trustcacerts -file i-da_me/i-da_me.crtEnter keystore password:
Certificate reply was installed in keystore
```

## From support chat with Comodo (just FYI):

first you will have to get the private key from them and use it to generate the PFX file
later convert this PFX into a JKS

_Step 1:_ You can use this openssl command to generate the PFX file
openssl pkcs12 -export -in my.crt -inkey my.key -certfile my.ca-bundle -out my.pfx
I have sent the above required files ( bundle and the certificate ) to your email address.

_Step 2:_ https://support.comodo.com/index.php?/Knowledgebase/Article/View/711/0/pfxp12-to-jks-java-keystore

## Useful links:

https://support.comodo.com/index.php?/comodo/Knowledgebase/Article/View/90/19/
https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/638/0/certificate-installation-java-based-web-servers-tomcat-using-keytool