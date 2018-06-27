Alexander
It's WORKING!!!
2:31:13 PM
Thank you so much  
2:31:25 PM
And can you please tell me what to do so I don't disturb support next year?
2:31:31 PM
Support...
You are welcome.
2:32:23 PM
You can import the new certificate to the keystore using the following command:
2:32:42 PM
keytool -import -keystore <keystore_filename> -trustcacerts -file <certificate_filename>
2:33:29 PM
Alexander
Yeah I tried this one but it was saying alias already exist
2:33:39 PM
did you import all the certs?
2:33:49 PM
Support...
You may need to import the intermediateCA file too:keytool -import -keystore i-da.me.jks -trustcacerts -file i-da_me/COMODORSAAddTrustCA.crt
2:33:52 PM
Yes.
2:34:29 PM
Alexander
Hmm you didn't do any alias just filename?
2:34:28 PM
Support...
The alias is not that important, you can use another alias.
2:34:45 PM
Alexander
and what about domain alias?
2:35:08 PM
Support...
I added an alias 'i-da'.
2:35:17 PM
keytool -import -alias i-da -keystore i-da.me.jks -trustcacerts -file i-da_me/i-da_me.crt
2:35:51 PM
Alexander
Hmm
2:35:52 PM
I see
2:36:03 PM
I hope it works when my previous certificate expires
2:36:21 PM
As far as I know the alias for domain should be the same
2:36:27 PM
it's matching the CSR request...
2:37:37 PM
Support...
If the private key and and certificate do not match, the certificate can't be installed nor imported to the keystore.
2:38:26 PM
Alexander
that's true, but
2:38:52 PM
"3. Import Entity/Domain certificate -> keytool -import -trustcacerts -alias mykey -file yourDomainName.crt -keystore domain.keystore You should receive a message: Certificate reply was installed in keystore if successful. It should NOT match the output of Step 1 or 2 above. "
2:39:05 PM
Did you get this message "Certificate reply was installed in keystore if successful"?
2:39:11 PM
Or just Certificate was added
2:39:32 PM
Support...
This is from your server:
2:39:39 PM
Enter keystore password:Certificate reply was installed in keystore
2:40:00 PM
[root@pognali ~]# keytool -import -alias i-da -keystore i-da.me.jks -trustcacerts -file i-da_me/i-da_me.crtEnter keystore password:
Certificate reply was installed in keystore

https://support.comodo.com/index.php?/comodo/Knowledgebase/Article/View/90/19/
https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/638/0/certificate-installation-java-based-web-servers-tomcat-using-keytool