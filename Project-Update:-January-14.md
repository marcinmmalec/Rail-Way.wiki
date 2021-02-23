I've added to the route list functionality and modified the server to use Luxon at Al's recommendation. The client also has Luxon installed just in case, but for now, I'm not doing anything with it.

At this time RouteList has been modified to include ListItem and ListSubItem. So the process is that RouteList creates a table with a header, then calls the server for route data, then uses mapping where each object/route sent by the server triggers a call for the ListItem component with the route data sent as a property. ListItem creates a table row (which was created in RouteList) and calls ListSubItem for each element in the row, and passing the relevant data as props. ListSubItem simply creates a td tag using the passed data. I've also added styling in RouteList.

In terms of structure, ListItem and ListSubItem are in their own folders located in the components folder. The new css file for RouteList is located in the RouteList folder.

Also as a note, remember to use npm i to update your node_modules folder because those files do not get pushed to github