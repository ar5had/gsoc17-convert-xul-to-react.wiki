# Calendar Properties Dialog

![Calendar Properties Dialog](https://raw.githubusercontent.com/arshdkhn1/gsoc17-convert-xul-to-html/master/dialog-images/calendar-properties-dialog/calendar-properties-dialog.png)

## State Object passed via message event

```js
{
  general: {
    disabled: false,
    forceDisabled: false,
    autoEnabled: false,
    color: "#deadbf",
    name: "Calendar",
    uri: "moz-storage-calendar://",
    readOnly: true,
    supressAlarms: false,
    canRefresh: false,
    refreshInterval: 30,
    cache: {
      supported: false,
      enabled: false,
      always: false
    },
    capabilities: {
      alarms: {
        popup: {
          supported: true
        }
      }
    },
    imip: {
      identity: {
        disabled: false,
        selected: "key1"
      }
    },
    identities: [
      {
        name: "Arshad <arshad@exmaple.com>",
        key: "key2"
      },
      {
        name: "Philipp <kewisch@exmaple.com>",
        key: "key1"
      }
    ]
  },
  ...other tabs data,
  source: "dialog-message"
}
```
**Note:** **source key** acts as an identifier that message is from parent xul wrapper. Some devtools extensions also talk via message event.

## Board Diagram
![calendar-properties-dialog-board-diagram](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/dialog-images/board-diagrams/calendar-properties-dialog.jpg?raw=true)

**Component docs can be found in form of inline comments in respective component code files.**
