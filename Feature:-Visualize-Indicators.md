In the Vue frontend application, there is a chart data model at:
`Root > App > Backtester > Result > ResultSummary > Chart`

The chart object has a data property inside of it, which looks like this:

``` javascript
<chart>.data:{
  candles:{},
  indicatorResults:{},
  report:{},
  roundtrips:{},
  trades:{}
}
```


### IndicatorResults Object
``` javascript
{
  main:[{...Object dataset}], // contains indicators which are drawn on the main chart
  subCharts:[{...Object subChart}] // contains sub charts which are drawn below in lister order
}
```

### SubChart Object
``` javascript
Object subChart:{
  title:"Stoch RSI",
  datasets:[{...Object dataset}]
}
```

### Dataset Object
``` javascript
Object dataset:{
  type:"bars",
  name:"histogram",
  range:[],
  colors:[],
  data:[{...Object datapoint}]
}
```
#### Properties
`type` : 

