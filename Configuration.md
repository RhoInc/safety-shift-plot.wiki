#Overview

The most straightforward way to customize a Safety Shift Plot is by using a configuration object whose properties describe the chart's behavior and appearance. Since the Safety Shift Plot is a Webcharts `chart` object, many default Webcharts settings are set in the [defaultSettings.js file](https://github.com/RhoInc/safety-shiftplot/blob/master/src/default-settings.js) as [described below](#Webcharts-Settings). Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings. 

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added to the Safety Shift Plot to facilitate data mapping and other custom functionality. These custom settings are described in detail below. All defaults can be overwritten by users.

# config
`object`

an object whose properties describe the chart in its entirety, including axes, labels, marks to be drawn, etc

## config.id_col
`string`

field in the `data` object containing the unique ID for the participant

**default:** `"USUBJID"`

## config.time_col
`character`

field in the `data` object containing visit information

**default:** `"VISITN"`

## config.value_col
`character`

field in the `data` object containing numeric results; non-numeric values found in the data are removed with a notification thrown to the log

**default:** `"STRESN"`

## config.measure_col
`string`

field in the `data` object containing the name of the outcome (example values: 'Temperature', 'Red blood cell count', 'Sodium')

**default:** `"TEST"`

## config.start_value
`string`

value of `config.measure_col` to be rendered in the histogram and shown in the measures control when the page loads

**default:** `null` (first value in data)

## config.measure
`object`

coming soon

**default:** ``

## config.x_param
`array`

coming soon

**default:** `null`

## config.y_param
`array`

coming soon

**default:** `null`

# Webcharts Settings
Many Webcharts appearance settings are set by default in the [defaultSettings.js file](https://github.com/RhoInc/safety-histogram/blob/master/src/defaultSettings.js). Defaults are as follows, and can be overwritten by the user: 

```javascript
//Standard webcharts settings
     x:{
        column:"shiftx",
        type:"linear",
        label:"Baseline Value",
        format:"0.2f"
    },
    y:{
        column:"shifty",
        type:"linear",
        label:"End of Study Value",
        behavior:"flex",
        format:"0.2f"
    },
    marks:[
        {
            type:"circle",
            per:["key"],
            radius:4,
            attributes:{
                'stroke-width': .5, 
                'fill-opacity':0.8
            },
            tooltip:"Baseline: [shiftx], Comparison: [shifty]"
        }
    ],
    gridlines: 'xy',
    resizable:false,
    width: 600,
    margin:{right:25, top: 25},
    aspect: 1

```
