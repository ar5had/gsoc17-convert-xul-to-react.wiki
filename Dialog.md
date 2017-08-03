# Dialog
![dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/dialog-images/components/dialog.png?raw=true)

[Dialog component](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/src/global/components/Dialog/dialog.js) acts like a wrapper which has nearly all the useful properties and methods that XUL `Dialog` element had.
Check the proptypes of [dialog component](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/src/global/components/Dialog/dialog.js) and [XUL dialog component](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XUL/dialog) page to know the valid attributes value. 

In components using Redux, `acceptDialog` and `cancelDialog` can be provided to any elements just by mapping the redux actions. 

**Note:** the main content of `dialog` element comes from `children` props. Check out the inline comments and proptypes of [Dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/src/global/components/Dialog/dialog.js) and [DialogButton](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/src/global/components/DialogButton/dialogbutton.js) component for more info.