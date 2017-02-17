#Overview
ae-shift-plot is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that allows users to compare lab and vital sign values between two time points. The chart uses the AdAM data standards by default, but can be customized to use any data set that is one record per measurement. Full details about chart configuration are [here](Configuration).

Users can:
* See the shift plot to compare lab and vital sign values between two time points
* See the number and percentage of participants displayed in the current view (updates with each user interaction)
* Change the measure of interest, and see an updated chart
* Change the baseline visit(s) of interest, and see an updated chart
* Change the comparison visit(s) of interest, and see an updated chart
* Click and drag across data points to show a linked listing of the underlying data
* Filter the shift plot for selected criteria, and see an updated chart (optional)


#Typical Usage
A typical chart created with ae-shift-plot looks like this when it is first loaded: 

![Example](https://github.com/RhoInc/safety-shift-plot/wiki/Pics/shift_plot.JPG)

The code to initialize the chart looks like this: 

```javascript

     var div = 'body';
    var settings = {       
        time_col: "VISITDY",
        measure_col: "test",
        value_col: "stresn",
        unit_col: "stresu"
    };

    var dataFile = 'labs_vitals.csv';
    d3.csv(dataFile, function (data){
        safetyShiftPlot(div, settings).init(data);
    });
```

Click [here](http://bl.ocks.org/jwildfire/546c93fa596fcf8a1fb3bfa4ad6671ac) to open an interactive version of the chart shown here. 

#Examples

- [Shift Plot chart using Sample Data](http://bl.ocks.org/jwildfire/546c93fa596fcf8a1fb3bfa4ad6671ac)
- [Shift Plot chart using ChartFoundry/React build](http://bl.ocks.org/jwildfire/cf0bf3cfae475d6089ab44d602a65379
)

