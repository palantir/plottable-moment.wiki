## Features
### Time Axis Localization
Plottable-Moment supports setting locales on Plottable's `Axes.Time`.  Using the moment.locale() endpoint, users can set predefined locales, or define their own. 

Plottable-Moment will override the default configuration list of `Axes.Time`, formatting it with the locale specified.

Example usage below:
```javascript
// Setting the locale on moment
moment.locale("fr");

var timeScale = new Plottable.Scales.Time();

// Default configuration list now aligns to current moment locale
var timeAxis = new Plottable.Axes.Time(timeScale, "bottom");
timeAxis.renderTo(svg);
```

Try it out: https://jsfiddle.net/zsfkg32b/19/