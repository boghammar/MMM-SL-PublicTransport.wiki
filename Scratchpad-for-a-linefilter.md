This is a redesign of the lines and direction filtering functions.

What needs to be achieved?

Potential new config along the lines that if present you need to list all lines, potentially with a direction limitation, that you want to see.

````
   ...
   stationid: [
     {
       id: nnnnn,
       name: 'name',
       lines: [ //Optional 
         {line: nnnn, dir: n},
       ]
     },
   ]
   ...
````