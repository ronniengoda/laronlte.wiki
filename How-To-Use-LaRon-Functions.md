## Hello below are examples of how you can use the LaRon Functions
**LaRonAPIRequest('URL','JSON data');**<br>
-This function can be used if an when you may need to make an API request to an endpoint URL with JSON data. You only need to provide the endpoint URL and the JSON data as parameters. The function will return the response from the endpoint URL.

# WIDGETS
![widgets](https://adminlte.io/uploads/images/adminlte-custom-skin-1.png)
**LaRonAlert("color","icon","title","content");**<br>
-This function is used to display an alert with content. You need to provide the alert color, icon: uses font awesome icons, you provide only the icon name eg if it is fa fa-user you only provide the user. You then provide alert title and content.
**LaRonBox("color","title","body");**<br>
-This function is used to display a box,which you can provide html ciontent in the body.<br>
**LaRonBoxLite("color","title","body");**<br>
-This function is used to display a box with a thin border at the top.<br>
**LaRonCallout("color","title","content");**<br>
-This function is used to dipslay a callout.<r>
**LaRonCustomTableCard("Color","Icon","Name","Count","Link");**<br>
-This function is used to display a card with text and link.<br>
**LaRonDataCard("color","name","icon","value");**<br>
-This is used to display a card with a counter eg a number and name.<br>
**LaRonDataCard2("color","name","icon","value");**<br>
--This is used to display a card with a counter eg a number and name.<br>
**LaRonModal("color","modalID","btntext","title","body");**<br>
-This function is used to display a modal.
# CHARTS
![google charts](http://www.techjunkgigs.com/wp-content/uploads/2017/12/google-chart.png)
**LaRonDonutChart("Title","height","width","['Col1Title', 'col2Title'],['row1',value], ['row2',value],['row3',value],['row4',value],['row5',value]")**<br>
-A donut chart is a pie chart with a hole in the center. You can create donut charts with the pieHole option:
**LaRonPieChart("Title","is3D:true,false","height","width","['Col1Title','Col2Title'],['row1',value], ['row2',value],['row3',value],['row4',value],['row5',value]")**<br>
-A pie chart that is rendered within the browser using SVG or VML. Displays tooltips when hovering over slices.
**LaRonBarChart("Title","Subtitle","['Col1', 'Col2','Col3','Col4'],['row1',value1, value2,value3],['row2',value1,value2,value3],['row3',value1,value2,value3],['row4',value1,value2,value]");**<br>
- bar charts are rendered in the browser using SVG or VML, whichever is appropriate for the user's browser. Like all Google charts, bar charts display tooltips when the user hovers over the data.
# QUERIES
**LaRonSQL("query");**<br>
-This function is used to perform queries such as update,insert,delete.you only pass in the query.<br>
**LaRonValue("query");**<br>
-This query is used to perform queries that return a single value like SELETC name FROM table<br>
**LaRonValues("query");**<br>
-This functin is used to perofrm queries which return multiple values like SELECT * FROM table<br>
# BUTTONS
![butons](https://s3.envato.com/files/235447125/preview-14.png)
**LaRonSocialButton("text","link","type","size");**<br>
-This function is used to display social buttons for various social media sites as shown in the image above.
**LaRonSplitButton("btn-type","btn-text","link * name,link * name");**<br>
-This function is used to display a split button. A split button is simply a button but with a drop down like a menu of links. You can provide as many links as possible. The format for adding links and titles is: LinkName * Link Kindly note the format and to add another set, simply separate with a comma and continue with the format.<br>
**LaRonAppButton("btn-name","btn-link","icon");**<br>
-This function is used to display the application button and it is very straight forward. You only need to provide the button name or title, provide the link and the icon as earlier discussed.<br>
**LaRonAppButtonBadge("btn-text","btn-icon","link","counter","color");**<br>
-This function is used to display the application button with a badge counter and it is very straight forward. You only need to provide the button name or title, provide the link and the icon as earlier discussed.

