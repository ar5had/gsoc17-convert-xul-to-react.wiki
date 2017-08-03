# Print Dialog

![Print Dialog](https://raw.githubusercontent.com/arshdkhn1/gsoc17-convert-xul-to-html/master/dialog-images/print-dialog/calendar-print-dialog.png)

## State Object passed via message event

```js
{
  printSettings: {
    title: "no title",
    layout: "LIST"
  },
  whatToPrint: {
    printEvents: true,
    printTasks: true,
    view: "CURRENT_VIEW",
    fromDate: "",
    toDate: ""
  },
  options: {
    showTasksWithNoDueDate: true,
    showCompletedTasks: true
  },
  iframe: "",
  source: "dialog-message"
}
```
**Note:** **source key** acts as an identifier that message is from parent xul wrapper. Some devtools extensions also talk via message event.

## Board Diagram
![calendar-properties-dialog-board-diagram](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/dialog-images/board-diagrams/print-dialog.jpg?raw=true)

**Component docs can be found in form of inline comments in respective component code files.**