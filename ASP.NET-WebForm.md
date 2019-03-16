# Page Lifecycle
[Microsoft Docs](https://docs.microsoft.com/en-us/previous-versions/ms178472(v=vs.140)) 
One thing to note is that validation happens after Page_load event. Use Page.isValid after page has loaded.
> If the request is a postback, control event handlers are called. After that, the Validate method of all validator controls is called, which sets the IsValid property of individual validator controls and of the page. (There is an exception to this sequence: the handler for the event that caused validation is called after validation.)

# AjaxControlTookit
See [Ajax Control Toolkit repo](https://github.com/DevExpress/AjaxControlToolkit) for code. 
When using AjaxControlTookit extnesion, set BehaviourID to reference the extension object in javascript.
```html
<cc:CalendarExtender BehaviourID="abc"/>
```
```javascript
$find(abc)
``` 
[$find](https://docs.microsoft.com/en-us/previous-versions/bb397441%28v%3dvs.140%29) is a shortcut of Sys.Application.findComponent Method.
