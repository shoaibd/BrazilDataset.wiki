<!-- Code from d3-graph-gallery.com -->
<!DOCTYPE html>
<meta charset="utf-8">

<!-- Load d3.js -->
<script src="https://d3js.org/d3.v4.js"></script>
<script src="https://code.jquery.com/jquery-3.4.1.min.js"></script>

<!-- Add 2 buttons -->
<button onclick="update(data1)">Variable 1</button>
<button onclick="update(data2)">Variable 2</button>

<!-- Create a div where the graph will take place -->
<div id="my_dataviz"></div>


<script>
    /*
refrecnce jqeruy for ajax
convert cvs to json for dev redable format
creaeted csv in git
*/
    $(document).ready(function () {


        $.ajax({
            type: "GET",
            url: "http://raw.githubusercontent.com/shoaibd/BrazilDataset/master/amazon1.csv",
            dataType: "text",
            success: function (data) {
                var csvData = data;
                var s = CSV2JSON(csvData);
                //alert("done!"+ csvData.getAllResponseHeaders()) - my fix makes this won't work...
            },
            error: function (request, status, error) {
                console.log(error);
            }
        });


        //https://stackoverflow.com/questions/18355354/csv-to-json-using-jquery

        function CSV2JSON(csv) {
            var array = CSVToArray(csv);
            var objArray = [];
            for (var i = 1; i < array.length; i++) {
                objArray[i - 1] = {};
                for (var k = 0; k < array[0].length && k < array[i].length; k++) {
                    var key = array[0][k];
                    objArray[i - 1][key] = array[i][k]
                }
            }

            var json = JSON.stringify(objArray);
            var str = json.replace(/},/g, "},\r\n");

            return str;
        }


        function CSVToArray(strData, strDelimiter) {
            // Check to see if the delimiter is defined. If not,
            // then default to comma.
            strDelimiter = (strDelimiter || ",");
            // Create a regular expression to parse the CSV values.
            var objPattern = new RegExp((
                // Delimiters.
                "(\\" + strDelimiter + "|\\r?\\n|\\r|^)" +
                // Quoted fields.
                "(?:\"([^\"]*(?:\"\"[^\"]*)*)\"|" +
                // Standard fields.
                "([^\"\\" + strDelimiter + "\\r\\n]*))"), "gi");
            // Create an array to hold our data. Give the array
            // a default empty first row.
            var arrData = [[]];
            // Create an array to hold our individual pattern
            // matching groups.
            var arrMatches = null;
            // Keep looping over the regular expression matches
            // until we can no longer find a match.
            while (arrMatches = objPattern.exec(strData)) {
                // Get the delimiter that was found.
                var strMatchedDelimiter = arrMatches[1];
                // Check to see if the given delimiter has a length
                // (is not the start of string) and if it matches
                // field delimiter. If id does not, then we know
                // that this delimiter is a row delimiter.
                if (strMatchedDelimiter.length && (strMatchedDelimiter != strDelimiter)) {
                    // Since we have reached a new row of data,
                    // add an empty row to our data array.
                    arrData.push([]);
                }
                // Now that we have our delimiter out of the way,
                // let's check to see which kind of value we
                // captured (quoted or unquoted).
                if (arrMatches[2]) {
                    // We found a quoted value. When we capture
                    // this value, unescape any double quotes.
                    var strMatchedValue = arrMatches[2].replace(
                        new RegExp("\"\"", "g"), "\"");
                } else {
                    // We found a non-quoted value.
                    var strMatchedValue = arrMatches[3];
                }
                // Now that we have our value string, let's add
                // it to the data array.
                arrData[arrData.length - 1].push(strMatchedValue);
            }
            // Return the parsed data.
            return (arrData);
        }


    });


    //d3.csv("/data/cities.csv").then(function (data) {
    //    console.log(data[0]);
    //});

    //d3.csv("https://github.com/shoaibd/BrazilDataset/blob/master/amazon1.csv").then(function (data) {
    //    console.log(data[0]);
    //});
    d3.csv("amazon1.csv", function (data) {
        //debugger;
        //for (var i = 0; i < data.length; i++) {
        //    console.log(data[i].year);
        //    console.log(data[i].state);
        //}
        console.log(data);
    });

    //d3.request("http://raw.githubusercontent.com/shoaibd/BrazilDataset/master/amazon1.csv")
    //    .mimeType("text/csv")
    //    .header("Access-Control-Allow-Origin", "*")
    //    .header('Access-Control-Allow-Methods: GET, POST, PATCH, PUT, DELETE, OPTIONS')
    //    .response(function (xhr) { return d3.csvParse(xhr.responseText); })
    //    .get(function (data) {
    //        console.log(data);
    //    });
    //d3.csv("http://raw.githubusercontent.com/shoaibd/BrazilDataset/master/amazon1.csv")
    //    .header("Access-Control-Allow-Origin", "*")
    //    .header('Access-Control-Allow-Methods: GET, POST, PATCH, PUT, DELETE, OPTIONS')
    //    .header('Access-Control-Allow-Headers: Origin, Content-Type, X-Auth-Token')
    //    .get(function (error, data) {
    //        console.log(data);
    //    });

// create 2 data_set
var data1 = [
   {group: "A", value: 4},
   {group: "B", value: 16},
   {group: "C", value: 8}
];

var data2 = [
   {group: "A", value: 7},
   {group: "B", value: 1},
   {group: "C", value: 20}
];

// set the dimensions and margins of the graph
var margin = {top: 30, right: 30, bottom: 70, left: 60},
    width = 460 - margin.left - margin.right,
    height = 400 - margin.top - margin.bottom;

// append the svg object to the body of the page
var svg = d3.select("#my_dataviz")
  .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
  .append("g")
    .attr("transform",
          "translate(" + margin.left + "," + margin.top + ")");

// X axis
var x = d3.scaleBand()
  .range([ 0, width ])
  .domain(data1.map(function(d) { return d.group; }))
  .padding(0.2);
svg.append("g")
  .attr("transform", "translate(0," + height + ")")
  .call(d3.axisBottom(x))

// Add Y axis
var y = d3.scaleLinear()
  .domain([0, 20])
  .range([ height, 0]);
svg.append("g")
  .attr("class", "myYaxis")
  .call(d3.axisLeft(y));

// A function that create / update the plot for a given variable:
function update(data) {

  var u = svg.selectAll("rect")
    .data(data)

  u
    .enter()
    .append("rect")
    .merge(u)
    .transition()
    .duration(1000)
      .attr("x", function(d) { return x(d.group); })
      .attr("y", function(d) { return y(d.value); })
      .attr("width", x.bandwidth())
      .attr("height", function(d) { return height - y(d.value); })
      .attr("fill", "#69b3a2")
}

// Initialize the plot with the first dataset
update(data1)

</script>