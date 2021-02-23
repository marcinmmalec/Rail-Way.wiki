Added POST and DELETE to server, and connected RoutesList component to API

POST and DELETE
At this time all three request types (GET, POST, and DELETE) use the same url (localhost:3001/routes). POST takes a json object that contains the following:
{
"name": STRING,
"arrivalHour": NUMBER,
"departureHour": NUMBER,
"arrivalMinute": NUMBER,
"departureMinute": NUMBER
}

and adds it to a routes array on the server. DELETE takes a json object that contains the following:
{
"id": NUMBER
}

that removes the specified index in the routes array.

RoutesList component connected to API
Note that at this time the RoutesList component was incomplete when I worked on it so I had to redo it to make it work. Whenever the component mounts for the first time (page refresh) the API is called via axios and gets the routes list. This list is then mapped into li tags.