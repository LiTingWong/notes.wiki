Having accessibility feature in mind before stating your project would be much more efficient than fixing the accessibility bugs. 

Microsoft's open source chrome extension is a handy plugin that helps you to check potential accessibility bugs: [Accessibility Insights for Web](https://chrome.google.com/webstore/detail/accessibility-insights-fo/pbjjkligggfmakdaogkfomddhfmpjeni)

# Common Accessibility Feature Guidance
## Default language
Define the default language used on the web page e.g. `lang="en-US"`

## Page Title
Provide page title `<Title>`

## Proper heading tags
Text that looks like headings should be wrapped in the heading tags. e.g `<H1>`

## Images must have `alt` attribute
Alt attribute provides alternative text for the image if the image failed to load or if the user relies on assist technology to hear the content on the page. Provide proper alternate text for image with specific purpose, if it is a decorative image, use `alt=""`

## Color Contrast 
Color should have a contrast ratio of 4:5:1. [WCAG](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html). 
Google chrome developer tool have handy features that let you compare color contrast of selected color.

## Keyboard Focus
Make sure focus is not lost and having proper order after operation. Common scenarios that will cause an illogical order:
- if a page has a dialog that has content in an `iframe`, by default browser won't tab into `iframe`, and can cause focus to stuck or not logical
- When there's an expandable menu, and moving focus to the menu, exit the menu with `esc` make sure the focus is moved back to the menu header
- When a submit button is pressed, focus should move to the first error caused field (and error should be read by screen reader, you can use `aria-describedby` to associate an error caused field to the error text, more on screen reader later)

Some times you may want to have a wrapped-around focus order. For example, when having a pop up dialog, you may want the focus to cycle in the elements inside the dialog until the dialog is closed. To do this, you can use this trick:
```html
<script>
$("#div1").on("focus", function(){
  $("#submit").focus();
});

$("#div2").on("focus", function(){
  $("#close").focus();
});
</script>
<div id="dialog">
  <div tabindex=-1 id='div1'/>
  <button id="close">close dialog</button>
  <button id="submit">submit>button</button>
  <div tabindex=-1 id='div2'/>
</div>
```


 

### `tabindex`
- Use `tabindex=-1` to make an element pro grammatically focus-able (but not reachable via tabbing)
- Use `tabindex=0` to make an usually not focusable element able to receive focus, such as `<div>`
- `tabindex` greater than 0 will disrupt the tabbing order of the page, it should not be used.

### Virtual Focus
When a user is using assitive technology, pressing up/down arrow keys will move the virtual focus to visible elements on the page, it is used by vision disabled to understand the content on the page. To ensure they are reading elements in an logical order, make sure elements are structured from top to bottom in reading order in html.  
For example:
```html
<table>
  <tr>
    <td><label for='startDate'>Start date</label></td>
    <td><label for='endDate'>End date</label></td>
  <tr>
  <tr>
    <td><input id='startDate'/></td>
    <td><input id='startDate'/></td>
  </tr>
</table>
```
Will cause screen reader to read "Start Date", "End Date", "Start Date input", "End Date input". This is not a logical order, whereas, the expected order should be "Start Date", "Start Date input", "End Date", "End Date input".
```html
<table>
  <tr>
    <td>
       <tr><label for='startDate'>Start date</label></tr>
       <tr><input id='startDate'/></tr>
    <td>
    <td>
       <tr><label for='endDate'>Enddate</label></tr>
       <tr><input id='endDate'/></tr>
    <td>
  <tr>
</table>
```


## Screen Reader
Vision disabled people rely on assistive technologies to read the page content .
### `role=alert` 
Alert role can be used to force screen reader to read an element. It can be handy when an element is inserted dynamically and requires user's attention. For example:
- transitional status such as "Please wait...", "Loading..."
- error text
- success/complete/submitted message

Three are various ways to make an alert "visible" to screen reader. e.g.
1. dynamically insert an element with `role=alert`
2. an element with `role=alert` was hidden by `display=none`, then become visible by `display=block\inline` etc


However, every browser works a little different with the role. For chrome, having `role=alert` on an element upon page load will force the screen reader to read the element first. But IE11 ignores the alert and read the page as usual.
- For such case, if you want to bring the attention to a specific element upon page load in IE, you could do so by moving the focus on the element 

### `aria-live`
Use `aria-live` to indicating a block of element is subject to change. Screen reader will be able to pick up the change when a change does happen.

### `aira-hidden`
Use this attribute if you want an element to be hidden from screen reader. 

### name, role, label
All controls should have labels such as `aria-label="xx"`. For more information see [name-role-value](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value)

For element with different purpose, some roles are predefined for use, such as `role=table`, `role=presentation` etc. Read [Role Taxonomy](https://www.w3.org/WAI/PF/GUI/roleTaxonomy-20060508.html) 

### table `summary`
For tables, use `role=table` and supply [caption and summary](https://www.w3.org/WAI/tutorials/tables/caption-summary/) to indicate the purpose of a table. If a table is for layout purpose, use `role=presentation` to indicate it's not a table that need to be read.

### `aria-expanded`
[Using aria-expanded to indicate the state of a collapsible element](https://www.w3.org/WAI/GL/wiki/Using_aria-expanded_to_indicate_the_state_of_a_collapsible_element)
