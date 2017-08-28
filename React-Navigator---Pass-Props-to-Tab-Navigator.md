**Scenario:**  
We have a list of Device, each has an unique ip. On press on of them we jump to a tab Navigator with the specific ip.

We have a TabNavigator inside StackNavigator

```js
const DeviceNavigator = StackNavigator ({
  DeviceList: { screen: DeviceListContainer },
  Device: { screen: SingleDevicePageNavigator,
    navigationOptions: ({navigation}) => ({
      title: navigation.state.params.ip,
    })
 }
});
```

```js
const SingleDevicePageNavigator = TabNavigator({
  //most basic, the params passed to `Device` will automatically be passed to it's sub pages. 
  //So we can access ip in `DeviceBasicContainer` with `this.props.navigation.state.params.ip;
  DeviceBasic2: { screen: DeviceBasicContainer }, 

  //We can also create some new props to `DeviceBasicContainer`
  DeviceBasic: { screen: props => <DeviceBasicContainer 
                                     {...props} 
                                     ip={props.navigation.state.params.ip}
                                     fixIp='192.168.20.99'
                                   /> },
});
```