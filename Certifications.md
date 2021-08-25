## 1. Create a Website Push ID

This step is well-explained in the [official doc](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/NotificationProgrammingGuideForWebsites/PushNotifications/PushNotifications.html)

First, go to [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list) section of your apple developer account.

<img src="https://github.zendesk.com/attachments/token/klpmtEdaJ1axMx2aPeOT1Af5P/?name=image.png" height="240" />

Next, click new identifier and select `Website Push IDs` and continue.

<img src="https://github.zendesk.com/attachments/token/2NuX9G87EBik50t3LavrpxoIw/?name=image.png" height="240" />

Register a Web Push ID

<img src="https://github.zendesk.com/attachments/token/UaZifh2WTzTnSeLJTL8pvdUIu/?name=image.png" height="240" />

Confirm that a new push id is registered. Notice that the filter is set as `Website Push IDs`

<img src="https://github.zendesk.com/attachments/token/OSf6KXQRMHtERW3G9xztm6DKt/?name=image.png" height="240" />

Click the push id you've created.

<img src="https://github.zendesk.com/attachments/token/tdYyMISk2NPxa9mx51MskpAb7/?name=image.png" height="240" />

Click `Create Certificate`.

<img src="https://github.zendesk.com/attachments/token/mAldvYMrgwaU4Hem957ag566O/?name=image.png" height="240" />

Upload your [CSR](https://stackoverflow.com/a/12126696/11792577) and click Continue.

<img src="https://github.zendesk.com/attachments/token/vY94NziQ0sBHKe62QXwJgzVLg/?name=image.png" height="240" />

Download your cert file `website_aps_production.cer`

## 2. Download Apple Worldwide Developer Relations Intermediate Certificate Expiration

Go to this [blog(Apple Worldwide Developer Relations Intermediate Certificate Expiration)](https://developer.apple.com/support/expiration/) or download directly [here(AppleWWDRCAG3.cer)](https://www.apple.com/certificateauthority/AppleWWDRCAG3.cer)

## 3. Convert cert files to pem files

cert.pem and key.pem
--------------------

Import `website_aps_production.cer` to Keychain Access.

<img src="https://github.zendesk.com/attachments/token/AsXlGtWwCXRnj0t68ob9b1zoe/?name=image.png" height="320" />

Export certificate and private key as `cert.p12` and `key.p12` respectively.

Use the following commands to convert p12 files to pem files:


```console
openssl pkcs12 -in cert.p12 -out cert.pem -nodes -clcerts
openssl pkcs12 -in key.p12 -out key.pem -nodes -clcerts
```

intermediate.pem
----------------

Similarly, use the following command to convert cer file to pem.

```console
 openssl x509 -inform PEM -in AppleWWDRCAG3.cer -out intermediate.crt
```

