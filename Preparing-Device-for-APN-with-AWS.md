# Bind IOS App to AWS SNS service
## General Flow
[[https://github.com/LiTingWong/notes/blob/master/wiki/PushNotification.png]]

## Prep
1. have AWS account ready
2. have an apple paid developer account ready
3. a physical device

[Reference](http://docs.aws.amazon.com/sns/latest/dg/mobile-push-apns.html)

## Create necessary certificates
First of all, the app need to be registered on Apple portal. Then, we will obtain a Push Notification Certificate to associate with the app. Once the step is done, the app is able to receive push notification.  

### 1. Register your app on Apple Developer Portal
- Create your app on apple developer portal (Explicit App ID)  
- Bundle id recommend to use reverse host name with app name e.g. `com.google.appname`  
- Enable push notification for this app

### 2. Create certifications for the APP
**Certificate signin request**  
Creation of any certificate requires a certificate signin request. We will generate a certificate signin request (csr) from keychain. It is essentially, a pair of public and private key. When we create a certificate, the created certificate will be bound to the key pair in the `.csr`.
- keycahin access -> certificate assistant -> request a certificate from a certificate authority
- save the file and remember it's location  
---
**1. ios development certificate**  
We will need this certificate when we create a provisioning profile. This is require to run your app on a physical device.
- go to certificate -> "+" -> chooses type -> upload the .csr -> download the certificate (.cer) 

**2. ios push notification certificate**
- click on the APP id, edit -> scroll down to enable push notification -> create certification
- upload the .csr -> download the certificate (.cer)
- the app is now associated with a push notification certificate. You can download the certificate for later importing to keychain. 

## Create Application Endpoint on AWS
**1. install the certificates to keycahin**
- click on the .cer files . 

**2. export the APS certificates from keychain as .p12 files.**  
Keychain automatically associate the private key from `.csr` to this certificate. So, when we export the certificate as `.p12`, it contains information for both certificate and the private key needed for authentication. 
- right click on the certicates -> export -> choose .p12 file type

**3. create Application Endpoint on AWS**
- go to AWS console, log in to your IAM(if necessary)
- SNS -> create Application Endpoint -> choose certificate (.p12) -> load from file

## setup xCode to run the app
1. Register your test device to Apple portal
    - device UDID: xcode, windows -> devices -> choose the deivce -> device identifier
2. create provisioning profile
    - apple developer portal -> provisioning profiles -> + -> profile name. bind the App ID and Device, choose a IOS development certificate
    - download the provisioning profile
3. Setup identity 
    - in General tab, put correct bundle identifier, and choose Automatically manage signin
    - choose the team (you might need to add the apple account to xcode if not already done so)
4. enable `PushNotification` and `Background Modes -> Remote notification` in Capabiillties
