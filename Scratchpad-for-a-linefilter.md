This is a redesign of the lines and direction filtering functions.

What needs to be achieved?

Potential new config along the lines that if present you need to list all lines, potentially with a direction limitation, that you want to see.

````
   ...
   stations: [
     {
       stationId: nnnnn,
       stationName: 'name',
       lines: [ //Optional, if excluded show all departures 
         {
           line: nnnn, 
           direction: n    //Optional, if exluded show all directions or if ``direction`` is configured only that direction.
         },
       ]
     },
   ]
   ...
````