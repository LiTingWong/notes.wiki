**Background:** The navigation state is store in Redux store.  
 
**What we want:** An independent tab navigator, use like a swiper. Its navigation state passed as props to children pages (not in redux store)

**Why not use swiper:** Swiper has some glitches, tab navigator is relatively simple and stable. And I can use the same function to determine if the sub page is active. 

**Why not hook in to Redux store:** Keep it independent so it's easy to replace if we decide to use other swiper instead.


Having a list of devices, on press one of them, jump to a tab navigator.
```js
const DeviceNavigator = StackNavigator ({
  DeviceList: { screen: DeviceListContainer },
  Device: { screen: DeviceContainer }
});

//Or, we can also put navigationOptions in config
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
//sample list item in DeviceList
<ListItem
   ip={item.ip}
   onPress={() => this.props.navigate(DeviceContainer.MODULE_NAME, { ip: item.ip })} //MODULE_NAME == Device
   title={item.ip}
/>
```

Configuring the tab navigator
```js
const SingleDevicePageNavigator = TabNavigator({
  DeviceBasic: { screen: DeviceBasicContainer },
  DevicePanel: { screen: DevicePanelContainer },
}, navigatorConfig);


class DeviceContainer extends Component {
  static navigationOptions = ({ navigation }) => ({
    title: navigation.state.params.ip, //use params passed in as title, this can be put in config if prefer
  });

  constructor(props) {
    super(props);
    this.state = {nav: SingleDevicePageNavigator.router.getStateForAction(NavigationActions.init())} //init route
  }

  onNavigationStateChange = (prevState, currentState) => {
    this.setState({nav: currentState});
  }

  render() {
    const ip = this.props.navigation.state.params.ip;
    return(
        <SingleDevicePageNavigator
          screenProps={{ip:ip, nav: this.state.nav}}
          onNavigationStateChange={this.onNavigationStateChange}
        />
    );
  }
}
```