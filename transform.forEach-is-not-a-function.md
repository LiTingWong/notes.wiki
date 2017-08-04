### Problem
I've been getting this error `transform.forEach is not a function` when trying to run my ios app. The same package pulled from git build in others environment but not mine. So it's obviously not the source code's error.  

### Solution
After reading [this thread](https://github.com/facebook/react-native/issues/13765), I blamed this fault to conflicted node modules. I also read [this thread](https://github.com/facebook/react-native/issues/14648), then problem was solved with the following steps:

1. remove the whole node_modules folder (`$ rm -rf node_modules`)
2. `$ yearn install` I guess yearn have different strategy to install node modules, and avoid the conflict
3. `$ watchman watch-del-all` clear cache
4. `$ npm start --reset-cache` 

Boom! It worked!!!

