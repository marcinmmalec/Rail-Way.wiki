* I've modified Puya Puya's ListItem contribution to create an onClick event that redirects from RouteList to RouteDetails. 
* I've added as many records to the database as I can from the Schedule Message Board, but I am concerned about what data we actually want in the database and then what is actually going to be displayed 
* * i.e are we sticking with only showing a route with starting station and ending station? Or perhaps we should show each station to station? Or maybe a different method?
* * This discussion has begun in campfire. 
* I've added a little error correction for if the server is unreachable for RouteList. So instead of the ugly promise error where "data" is undefined. It just says the services is unavailable.
* * Maybe turn the error correction into components
* * Perhaps we can add a loading screen for when the connection/server is slow?
* I've added a barebones event notification system. It resides in route.js (not train routes, but URL routes) in the client. It simply pulls from an array of objects and displays that notification and whether it is urgent or informative