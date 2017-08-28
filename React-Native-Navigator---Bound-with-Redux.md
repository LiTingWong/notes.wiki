In `navigation/reducer`
```js
import AppNavigator from 'AppNavigator.js'
import { NavigationActions } from 'react-navigation';

const initialState = AppNavigator.router.getStateForAction(NavigationActions.init());

export function nav(state = initialState, action) {
  const nextState = AppNavigator.router.getStateForAction(action, state);
  return nextState || state;
};
```

In `reducers`
```js
import { combineReducers } from 'redux'
import { nav } from './navigation/reducers'

const appStore = combineReducers({
  nav,
})

export default appStore
```

Configure the Navigator in `AppNavigator.js`
```js
const AppNavigator = TabNavigator({
  Home: {
    screen: HomeContainer,
    navigationOptions: ({navigation}) => ({
      tabBarLabel: HomeContainer.navigationOptions.tabBarLabel,
    })
  },
  DevicesTab: {
    screen: DeviceNavigator,
    navigationOptions: ({navigation}) => ({
      tabBarLabel: DeviceGroupsContainer.navigationOptions.tabBarLabel,
    })
  }
}, {
  initialRouteName: 'Home',
  tabBarPosition: 'top',
  swipeEnabled: true,
  lazy: true,
  tabBarOptions: {
    // activeBackgroundColor:
    style: {
      height: 50,
      marginTop: 0,
      backgroundColor: 'rgb(33, 150, 243)',
      //borderBottomWidth: 1,
      //borderColor: 'black'
    },
    showLabel: true,
    activeTintColor: 'white',
    inactiveTintColor: "rgb(220, 220, 220)",
    inactiveLabelColor: "lightgrey",
    labelStyle: {
      fontSize: 16,
      fontWeight: '800',
    },
    tabStyle: {
      marginTop: 20,
      marginBottom: 10,
    }
  },
});

export default AppNavigator;
```

In `App.ios.js`
```js
<script src="localhost:8097:8097"></script> //this is for react-detools
import { bindActionCreators } from 'redux';
import { connect } from 'react-redux';
import React, { Component } from 'react';
import { addNavigationHelpers } from 'react-navigation';

import AppNavigator from './components/Router.ios'

class App extends Component {
  render() {
    return(
      <AppNavigator navigation={addNavigationHelpers({
          dispatch: this.props.dispatch,
          state: this.props.nav,
        })}
      />
    );
  }
}


function mapStateToProps(state) {
  return {
    nav: state.nav,
  };
}

export default connect(mapStateToProps, null )(App); //set `mapDispatcherToProps` as null to have `dispatch` in props
```


