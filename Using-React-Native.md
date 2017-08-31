# Setting up
## Create first project
follow the [tutorial](https://facebook.github.io/react-native/docs/getting-started.html) on facebook

## Commands
- `run-ios` would build, run package and start the project in simulator
- `npm start` to run the packager manually on port 8081
- go to `http://localhost:8081/debugger-ui` to use the debugger




# Troubleshooting on Physical Device
## Can't reach localhost:8081
Packger is running on the pc's localhost port 8081, we want to tell the app to connect to the debugger to this address.

1. find the ip address of your pc
on command line
```
ifconfig | grep "inet " | grep -Fv 127.0.0.1 | awk '{print $2}'
#grep -F: match fixed string -v: exclude
#awk $2: the second token
```

2. modify the url in `node_modules/react-native/Libraries/WebSocket/RCTWebSocketExecutor.m`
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

/**** add the below *******/ 
[[RCTBundleURLProvider sharedSettings] setDefaults];
#if DEBUG
  [[RCTBundleURLProvider sharedSettings] setJsLocation:@"192.168.0.105"];
#endif
/**************************/
jsCodeLocation = [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index.ios" fallbackResource:nil];
```
[Reference](https://github.com/facebook/react-native/issues/6035)