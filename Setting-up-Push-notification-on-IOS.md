# Bind IOS App to AWS SNS service
## What are we doing?
we want to hook up your ios app with AWS sns service.

### General flow:
1. have AWS account ready
2. have an apple paid developer account ready
3. a physical device
4. get necessary certification from app portal
5. create platform application on AWS (so AWS is aware of your app)

[Reference](http://docs.aws.amazon.com/sns/latest/dg/mobile-push-apns.html)

### Create necessary certificates
2. need Explicit App ID
    - create your app within apple developer portal (Explicit App ID)
    - bundle id recommend to use reverse host name with app name e.g. com.google.appname
    - enable push notification for this app
3. need certification for the APP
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
4. install the certificates to keycahin
    - click on the .cer files
5. export the APS certificates from keychain as .p12 files
    - right click on the certicates -> export -> choose .p12 file type
6. create Application Endpoint on AWS
    - go to AWS console, log in to your IAM(if necessary)
    - SNS -> create Application Endpoint -> choose certificate (.per) -> load from file

### setup xCode to run the app
1. Register your test device to Apple portal
    - device UDID: xcode, windows -> devices -> choose the deivce -> device identifier
2. create provisioning profile
    - apple developer portal -> provisioning profiles -> + -> profile name. bind
      the App ID and Device
    - download the provisioning profile
3. import provisioning profile to xcode  
    - in xCode, search for signin, import your provisioning profile

#Trouble Shoot
## Can't reach localhost:8081
Packger is running on the pc's localhost port 8081, we want to tell the app to connect to the debugger to this address.

1. find the ip address of your pc
on command line
```
ifconfig | grep "inet " | grep -Fv 127.0.0.1 | awk '{print $2}'
#grep -F: match fixed string -v: exclude
#awk $2: the second token
```

2. modify the url in RCTWebSocketExecutor.m
```
# use 192.168.0.105 as PC IP as example
#replace
NSString *host = [[_bridge bundleURL] host] ?: @"localhost";

#to 
NSString *host = [[_bridge bundleURL] host] ?: @"192.168.0.105";
```

## Uncaught NetworkError: Failed to execute 'importScripts' on 'WorkerGlobalScope

add in AppDelegate.m
```
NSURL *jsCodeLocation;

//add the below 
[[RCTBundleURLProvider sharedSettings] setDefaults];
#if DEBUG
  [[RCTBundleURLProvider sharedSettings] setJsLocation:@"192.168.0.105"];
#endif

jsCodeLocation = [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index.ios" fallbackResource:nil];
```
[Reference](https://github.com/facebook/react-native/issues/6035)


{
"APNS_SANDBOX":"  {    \"aps\":    {    \"alert\":   \"hi\"    ,   \"sound\":     \"default\"  ,   \"badge\"  : 2   }     }"
}
