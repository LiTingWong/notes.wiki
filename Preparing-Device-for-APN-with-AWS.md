# Bind IOS App to AWS SNS service
### General flow:
1. have AWS account ready
2. have an apple paid developer account ready
3. a physical device
4. get necessary certification from app portal
5. create platform application on AWS (so AWS is aware of your app)

[Reference](http://docs.aws.amazon.com/sns/latest/dg/mobile-push-apns.html)

### Create necessary certificates
1. need Explicit App ID
    - create your app on apple developer portal (Explicit App ID)
    - bundle id recommend to use reverse host name with app name e.g. `com.google.appname`
    - enable push notification for this app
2. need certification for the APP
    - need a certificate signin request
      - generate csr (certificate signin request) from keychain, this is a pair of public and private
      - keycahin access -> certificate assistant -> request a certificate from a certificate authority
      - save the file and rmb it's location
    1. ios development certificate
        - go to certificate -> "+" -> chooses type -> upload the .csr -> download the certificate (.cer)
    2. ios push notification certificate
        - click on the APP id, edit -> scroll down to enable push notification -> create certification
        - upload the .csr -> download the certificate (.cer)

### Create Application Endpoint on AWS
1. install the certificates to keycahin
    - click on the .cer files
2. export the APS certificates from keychain as .p12 files
    - right click on the certicates -> export -> choose .p12 file type
3. create Application Endpoint on AWS
    - go to AWS console, log in to your IAM(if necessary)
    - SNS -> create Application Endpoint -> choose certificate (.p12) -> load from file

### setup xCode to run the app
1. Register your test device to Apple portal
    - device UDID: xcode, windows -> devices -> choose the deivce -> device identifier
2. create provisioning profile
    - apple developer portal -> provisioning profiles -> + -> profile name. bind the App ID and Device, choose a IOS development certificate
    - download the provisioning profile
3. Setup identity 
    - in General tab, put correct bundle identifier, and choose Automatically manage signin
    - choose the team
4. enable PushNotification and Background Modes -> Remote notification in Capabiillties
