## Can't reach localhost:8081
Packger is running on the pc's localhost port 8081, we want to tell the app to connect to the debugger to this address.

1. find the ip address of your pc
on command line
```
ifconfig | grep inet
```

2. modify the url in RCTWebSocketExecutor.m
```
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
"APNS_SANDBOX":"{\"aps\":  {\"sound\": \"default\", \"content-available\": 1} , \"payload\": \"hi\"}"
}



{
  "APNS_SANDBOX":"aps": {
    "alert": {
      "body": "body 16:03:49.889",
      "title": "title"
    },
    "badge": 1,
    "sound": "default"
  },
  "payload": "{\"your-key\":\"your-value\"}"
}


{
"APNS_SANDBOX":"{\"aps\":{\"alert\":\"hi\", \"sound\"nte: \"default\", \"badge\": 2}}"
}


{
"APNS_SANDBOX":"  {    \"aps\":    {    \"alert\":   \"hi\"    ,   \"sound\":     \"default\"  ,   \"badge\"  : 2   }     }"
}
