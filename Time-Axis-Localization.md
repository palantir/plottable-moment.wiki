When plottable-moment.js loads onto the page, it modifies the behavior of Plottable's Time Axis so that the default configuration list formats to the current locale (determined by moment).

Thus, you can now use moment's localization API in order to have Plottable's Time Axis work under a given locale.

One example is to use moment's localization API through pure Javascript
```javascript
var localeData = {
    months: ["Foo", "Bar", "Baz", "Foobar", "Brandon", "Cassie", "Justin", "Zoe", "Yun", "Hadoop", "Andrei", "Christina"],
    monthsShort: ["Fo", "Br", "Bz", "Fobr", "Bn", "Cs", "Jt", "Ze", "Yn", "Hdp", "Adr", "Chr"]
};
moment.locale("foo", localeData);

var timeScale = new Plottable.Scales.Time();
var startDate = new Date(2000, 6, 17);
var endDate = new Date(2000, 11, 17);
timeScale.domain([startDate, endDate]);
var timeAxis = new Plottable.Axes.Time(timeScale, "bottom");
timeAxis.renderTo(svg);
```

The resulting axis looks like:

![screen shot 2015-10-01 at 4 05 48 pm](https://cloud.githubusercontent.com/assets/1448299/10236016/591110da-6856-11e5-9b4e-29635285bbf9.png)

Another way is to load one of moment's locale javascript files.
All of them are on Github (https://github.com/moment/moment/tree/develop/locale), and they are also all included in their bower package.
In your html file, reference one of the locales like below
```html
<script src="../bower_components/moment/locale/af.js"></script>
```

After the locale loads, moment will switch to that locale.
Then, you can write your javascript:
```javascript
var timeScale = new Plottable.Scales.Time();
var startDate = new Date(2000, 6, 17);
var endDate = new Date(2000, 11, 17);
timeScale.domain([startDate, endDate]);
var timeAxis = new Plottable.Axes.Time(timeScale, "bottom");
timeAxis.renderTo(svg);
```

The resulting axis looks like:

![screen shot 2015-10-01 at 4 16 04 pm](https://cloud.githubusercontent.com/assets/1448299/10236197/c7876c84-6857-11e5-90f8-ff0c68feb3ea.png)