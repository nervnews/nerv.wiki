# D3js

*D3* is a JavaScript library for producing dynamic, interactive data visualizations in web browsers. It makes use of the widely implemented SVG, HTML5, and CSS standards.

To start working with D3js just add the following line: 
```javascript
<script src="https://d3js.org/d3.v4.js"></script>
```

D3 lingo: 

__SELECTIONS:__

D3 allows you to bind arbitrary data to a Document Object Model (DOM), and then apply data-driven transformations to the document. For example, you can use D3 to generate an HTML table from an array of numbers. Or, use the same data to create an interactive SVG bar chart with smooth transitions and interaction.

D3 employs a declarative approach, operating on arbitrary sets of nodes called selections. 

D3 provides numerous methods for mutating nodes: setting attributes or styles; registering event listeners; adding, removing or sorting nodes; and changing HTML or text content. These suffice for the vast majority of needs. Direct access to the underlying DOM is also possible, as each D3 selection is simply an array of nodes.

__DYNAMIC Properties:__

Styles, attributes, and other properties can be specified as functions of data in D3, not just simple constants. 

D3 provides many built-in reusable functions and function factories, such as graphical primitives for area, line and pie charts.

Computed properties often refer to bound data. Data is specified as an array of values, and each value is passed as the first argument (d) to selection functions. With the default join-by-index, the first element in the data array is passed to the first node in the selection, the second element to the second node, and so on. For example, if you bind an array of numbers to paragraph elements, you can use these numbers to compute dynamic font sizes:

``` javascript
d3.selectAll("p")
  .data([4, 8, 15, 16, 23, 42])
    .style("font-size", function(d) { return d + "px"; });
```

Once the data has been bound to the document, you can omit the data operator; D3 will retrieve the previously-bound data. This allows you to recompute properties without rebinding.


__Example__

```html

<html>
<head>
  <script src="https://d3js.org/d3.v4.js"></script>
</head>
<body>
  <svg width="100%" height="100%">
  </svg> 

  <script>
    var data = [32, 13, 25, 29, 36];
    var svg = d3.select('svg');

    //this is where the data binding happens
    svg.selectAll("circle")
       .data(data)
       .enter().append('circle')  // this where circle is created and appended to svg
         .attr('cx', function(d) {return 300;}) // x - coordinate
         .attr('cy', function(d) {return 200;}) // y - coordinate 
         .attr('r', function(d){return 10;}) // radius
         .attr('fill', function(d){return red;}) // color
  </script>
</body>
</html>
```

