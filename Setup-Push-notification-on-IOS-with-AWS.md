We will use React-Native-Push-Notification library to implement push notification on ios.

## Installation
In your project directory, run the command
```
npm install --save aws-sdk
npm install --save react-native-push-notification
react-native link
```
[react-native-push-notification](https://github.com/zo0r/react-native-push-notification), [aws-sdk](https://www.npmjs.com/package/aws-sdk)

### Manual Installation
if the above doesn't work, try the following in Xcode
- add `RCTPushNotification.xcodeproj` to the project libraries
  - find the above file from `node_modules`->`react-native`->`Libraries`->`PushNotificationIOS`
  - open Xcode, on the left pan, locate the Libraries folder, drag the file to this folder
- add `libRCTPushNotification.a`(in Xcode, Project structure -> Libraries -> `RCTPushNotification.xcodeproj`->`Products`) to `Link Binary With Libraries` under `Build Phases` (by dragging)

### Setup app
in xcode -> `Capabilities` toggle on `Push Notification` and `Background Modes`

## Code
Creaet a module, called `PushController`
```JavaScript
import PushNotification from 'react-native-push-notification';
import AWS from 'aws-sdk/dist/aws-sdk-react-native';

const sns = new AWS.SNS({
  'region': 'us-west-2',
  accessKeyId: 'Your access key id',
  secretAccessKey: 'your secret access key', //provided when a new access key is created
});
```
```JavaScript
componentDidMount() {
    PushNotification.configure({
      onRegister: (token) => {
        //craete a platfrom end point to this device
        sns.createPlatformEndpoint({
          PlatformApplicationArn: 'Your plartform application arn', 
          Token: token.token
        }, (err, data) => {
          if (err) {
            console.log(err);
          }
          else {
            //Subscribe this device to a topic
            sns.subscribe({
              Protocol:  'application',
              TopicArn: 'your topic arn',
              Endpoint: data.EndpointArn
            }, (err, data) => {
              if (err) console.log(err);
              else {
                console.log(data);
              }
            });
          }
        });
      },
      onNotification: (notification) => {
        console.log( 'NOTIFICATION:', notification );
        PushNotification.getApplicationIconBadgeNumber((num) => {
          PushNotification.setApplicationIconBadgeNumber(notification.badge);
        });
      },
    });
  }
```
`onNotification` is only called when the app is in foreground. 

In AppDelegate.m
```JavaScript
/*** add the import ***/
#import <React/RCTPushNotificationManager.h>

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
...
}

/**** add the following ***/

// Required to register for notifications
- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings
{
[RCTPushNotificationManager didRegisterUserNotificationSettings:notificationSettings];
}
// Required for the register event.
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken
{
[RCTPushNotificationManager didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
}
// Required for the notification event. You must call the completion handler after handling the remote notification.
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo
                                                      fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler
{
 [RCTPushNotificationManager didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
}
// Required for the registrationError event.
- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error
{
[RCTPushNotificationManager didFailToRegisterForRemoteNotificationsWithError:error];
}
// Required for the localNotification event.
- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification
{
[RCTPushNotificationManager didReceiveLocalNotification:notification];
}
/***********/
@end
```
### AWS
1. Sample payload for publishing to endpoint
```
{
"APNS_SANDBOX":"{\"aps\":{\"alert\":\"hi\",\"sound\":\"default\",\"badge\": 2}}"
}
```
2. Sample payload for publishing to topic
```
{
"default": "hi", 
"APNS_SANDBOX":"{\"aps\":{\"alert\":\"hi\",\"sound\":\"default\",\"badge\": 2}}"
}
```
Need badge number to update the badge count on app. The badge count needs to be an int.