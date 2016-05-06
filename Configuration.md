#Custom Data Mappings
Several custom settings that are not available in the base Webcharts library have been added to the safety histogram chart to facilitate data mapping. Default values are provided to map data from the AdAM data standard to the w
Webcharts configuration object. The defaults can be overwritten to use other data standards by the user, when initializing a chart.

| Settings Variable | Variable       | Description                   | Default                | Required? |
|-------------------|----------------|-------------------------------|------------------------|-----------|
| id_col            | Participant ID | Unique participant identifier | USUBJID                | Y         |
| time_col          | Measure Timing | Timing of collection          | VISITN                 | Y         |
| measure_col       | Measure        | Name of measure               | TEST                   | Y         |
| value_col         | Value          | Value of measure              | STRESN                 | Y         |

#Custom appearance Settings
Two additional custom settings, not used for data mapping, are included in this library.

| Parameter   | Default                      | Details                                                                              |
|-------------|------------------------------|--------------------------------------------------------------------------------------|
| start_value | null                         | Specifies a value of `settings.measure_col` to be displayed when the chart is loaded |
| Measure     | _See details_                | Synced to the current value of 'settings.start_value'                                |
| x_params    | {visits: null, stat: "mean"} |                                                                                      |
| y_params    | {visits:null, stat: "mean"}  |                                                                                      |

# Webcharts Settings 
The following Webcharts settings are provided by default, but can be overwritten by the user when initializing the chart. Additional documentation for each setting is available in the [Webcharts wiki](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) 

| Parameter           | Default                                    |
|---------------------|--------------------------------------------|
| x.column            | 'shiftx'                                   |
| x.type              | 'linear'                                   |
| x.label             | 'Baseline Value'                           |
| x.format            | '0.2f'                                     |
| y.column            | 'shifty'                                   |
| y.type              | 'linear'                                   |
| y.label             | 'End of Study Value'                       |
| y.behavior          | 'flex'                                     |
| y.format            | '0.2f'                                     |
| marks[0].type       | 'circle'                                   |
| marks[0].per        | ['key']                                    |
| marks[0].radius     | 4                                          |
| marks[0].attributes | {'stroke-width': .5, 'fill-opacity': 0.8}  |
| marks[0].tooltip    | 'Baseline: [shiftx], Comparison: [shifty]' |
| gridlines           | 'xy'                                       |
| resizable           | false                                      |
| width               | 600                                        |
| margin              | {right: 25, top 25}                        |
| aspect              | 1                                          |

#Controls
Default controls are based on columns established in the [custom data mappings](Configuration#custom-data-mappings). 


| Control Type | Column/Setting       | Control Object                                                                                                             |
|--------------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| Filter       | `settings.measure_col`| {label: "Lab test", type: "subsetter"}                                                              |
| Filter       | `settings.sex_col`           | {label: "Sex", type: "subsetter"}                                                             |
| Filter       | `settings.race_col` | {label: "Race", type: "subsetter"}                                                     |
| Filter       | `settings.time_col` | {label: "Visit", type: "subsetter",  multiple: true}                                                 |
