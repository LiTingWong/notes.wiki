# Coding Guidelines in React

## General Structure

### Separate logic and presentational components
Separating the controlling logic and pure presentational components makes the code much easier to follow. When working on new changes it's easy to know which part is concerned. It also ensures  work on UI changes doesn't touch the state logic. Check [redux doc](http://redux.js.org/docs/basics/UsageWithReact.html) for more information.

When writing presentational components, follow the order: 
1. pure component 
2. stateless (functional) component 
3. stateful component

In generall, pure component performs a shallow props and state comparison which avoids re-rendering when props and states are the same（it uses shouldComponentUpdate). It has the fastest performance. However, it can potentially decrease the performance by unnecessarily looping through objects/arrays to perform the comparison. Therefore, if the component's props would always be different(e.g. comoplex data sturcture with new reference, pasisng new object), then there's no gain in using pure component. 
On the otherhand, functional component is simple and easy to understand, use it over stateful component. The two are similar in performance wise. 

this [blog](https://medium.com/modus-create-front-end-development/component-rendering-performance-in-react-df859b474adc) explains in depth

example of pure comonent
```javascript
// Pure Component
class Pure extends React.PureComponent {  
  render() {
    return <View><Text>{this.props.displayMsg}</Text></View>
  }
}

// Pure stateful with disabled updates
class Pure extends Component {
  shouldComponentUpdate() {
    return false;
  }

  render () {
    return <View><Text>{this.props.displayMsg}</Text></View>;
  }
}
```


example of functional(stateless) component
```javascript
LoadingBox.propTypes = {
  msg: PropTypes.string
}

export default function LoadingBox({ msg=null }) {
  const displayMsg = (msg == null) ? 'Loading... Please wait...':  msg;
  return <View><Text>{displayMsg}</Text></View>
}

//same
LoadingBox = () => {
  return <h1>Hello</h1>;
}
```
<br/>

### Primary Data in Store, secondary local data in state
Store primary component data (fetch payload, and it's communication data such as loading state, error) in redux Store, and use react state for component's local state, such as UI changes. 
<br/>
[blog](http://jamesknelson.com/5-types-react-application-state/) for organizing store/state  
<br/>
<br/>


## Writing the Code

### Ordering

**Ordering of methods for class that extends React.Component:**
Keeping an neat ordering of methods will increase readability of code. We write codes in the below ordering that generally maps to react lifecycle.

1. optional static methods
2. constructor
3. getChildContext
4. componentWillMount
5. componentDidMount
6. componentWillReceiveProps
7. shouldComponentUpdate
8. componentWillUpdate
9. componentDidUpdate
10. componentWillUnmount
11. clickHandlers or eventHandlers like onClickSubmit() or onChangeDescription()
12. getter methods for render like getSelectReason() or getFooterContent()
13. optional render methods like renderNavigation() or renderProfilePicture()
14. render  

* NO functions should go in between react lifecycle functions(1~10)
* helper functions follows the functions it helps

**How to define propTypes, defaultProps, contextTypes, etc...**
```js
import React from 'react';
import PropTypes from 'prop-types';

const propTypes = {
  id: PropTypes.number.isRequired,
  url: PropTypes.string.isRequired,
  text: PropTypes.string,
};

const defaultProps = {
  text: 'Hello World',
};

class Link extends React.Component {
  static methodsAreOk() {
    return true;
  }

  render() {
    return <a href={this.props.url} data-id={this.props.id}>{this.props.text}</a>;
  }
}

Link.propTypes = propTypes;
Link.defaultProps = defaultProps;

export default Link;
```

### Arrow function and bound function in render should be avoided  
Writing arror function in render means creating a new function everytime render is called. This will caused the component to be rerendered even though it's other props are the same.
```javascript
//arrow in render, bad
render <Button onClick={()=>true}/>

//bound func in render, bad
onClick(){
    return true
}
render <Button onClick={this.onClick.bind(this)}

//this is equivalently bad as above
render() {
    onClick = this.onClick.bind(this)
    return <Button onClick={this.onClick}
}
```
should be written as 
```javascript
onClickHandler() {
  //`this` is not bound, use this format when you want to access the attributes of the child component
  return true
}

render() <Button onClick={this.onClickHandler}/>
```
or
```javascript
onClickHandler = () => {
  //`this` is bound to the current this
  return this.setState({})
}

render() <Button onClick={this.onClickHandler}/>
```
This [blog](https://daveceddia.com/avoid-bind-when-passing-props/) has great explanation on function as argument's performance. 
<br/>




### Use spread operator instead of Object.assign
Spread operator is introduced in ES6, it's similar to `Object.assign` but more readable and intuitive.  
```javascript
state = {foo:'bar', foo2:'bar2'}

//instead of use
return Object.assign({}, state, {'foo2':'bar3'}) 

//use
return {...state, foo2: 'bar3'}

//both return
{
  "foo": "bar",
  "foo2": "bar3"
}  

```
note: spread operator is also handy when passing props to function
e.g.
```javascript
foo = (x, y) => x + y

params = [1, 2]
foo(...params) //return 3
```
<br/>

### Function definition
Always put function definition to the newly created fnuctions, especially those shared among multiple components. 
e.g.
```js
/**
 * do error checking and return either rnull or the actual url data of the targeted urlEndpoint
 * @param  {[Object]} pageData    [page data from store]
 * @param  {[Object]} pageState   [page state from store]
 * @param  {[Stirng]} urlEndpoint [targeted url]
 * @return {[array]}              [[urlData, urlState]]
 */
export function parseDataAndState(pageData, pageState, urlEndpoint) {
```
<br/>


### Proptypes 
Always put proptypes for the presentaional component in react. e.g.  
for functional component
```js
DeviceDetailed.propTypes = {
  theSwitch: PropTypes.object.isRequired,
}

export default function DeviceDetailed({ theSwitch={} }) {
  ...
}
```

for classical component
```js
class DevicePanel extends Component {
  constructor(props){ super(props) }

  static propTypes = {
    panel: PropTypes.object.isRequired,
  }
  ...
}
```

## More general coding guideline
Following are more general guidelines for react and js, if there are conflicts with this document, the above guideline takes precedence. 
- [airbnb react coding guideline](https://github.com/airbnb/javascript/tree/master/react)
- [airbnb javascript guideline](https://github.com/airbnb/javascript)
