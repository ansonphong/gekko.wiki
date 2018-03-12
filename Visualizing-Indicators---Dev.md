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

The `indicatorResults` object contains the following structure:

``` javascript
{
  main:[{...indicatorData}], // contains indicators which are drawn on the main chart
  subCharts:[{...subChart}] // contains sub charts which are drawn below in lister order
}

subChart:{
  title:"Stoch RSI",
  datasets:[{...dataset}]
}

dataset:{
  type:"bars",
  name:"histogram",
  range:{},
  colors:[],
  data:[{...data_point}]
}
```

