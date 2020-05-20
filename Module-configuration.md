# modules

JSON configuration objects for Wegue modules.

## General

The `modules` object contains sub-objects, wheras the key is the indetifier for the module and the value is the dedicated module configuration. For example:

```json
  "wgu-layerlist": {
    "target": "menu",
    "win": true,
    "draggable": false
  }
```

The following properties can be applied to all map layer types:

| Property          | Mandatory | Meaning | Example |
|-------------------|-----------|---------|---------|
| target            | x | Where should the button to enable/disable the module be rendered. Valid options are `menu` or `toolbar` | `"target": "menu"`. |
| win               | x | Boolean value to mark if the module has a window as sub component to show addition module UI elements. | `"win": true"` |
| draggable         |   | Boolean value to enable a window module be draggable over the viewport. Only applies if `win` is set to `true`. **CAUTION: This feature is experimental and not recommended for production usage.** | `"draggable": false` |
| initPos           | | The initial position for the module window in absolute viewport coordinates. Only applies if `win` is set to `true`. | `"initPos": {"left": 8, "top": 74}` |
| darkLayout        |  | Boolean value to ensure that your module element (mostla a button) is rendered bright since your basic theme color is dark.  | `"darkLayout": true` |