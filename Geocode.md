In a nutshell:

   `Let X,Y be latitude,longitude`

   `Truncate both to the 5th decimal point and convert to integers multiplying by 100000`

   `Let XY = X+Y and YX = X-Y`

   `Convert XY,YX to binary, and merge them into XYX by interleaving the bits`

   `Convert XYX to decimal`

   `Encode XYX to base 36 using as alphabet 0..9A..Z or an alphabet consisting of geonames`

Decoding follows the reverse process
`
