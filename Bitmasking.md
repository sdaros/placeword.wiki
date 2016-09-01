Bitmasking will be used to encode extra information. The following diagramms should illustrate this:

Bitmask values are added to the coordinates that will be encoded. This allows us to add extra information. 

#### Degree bitmask (16200 + 127 = 16327 words needed, fits in 14 bits)

Version |Not-assigned|neg. latitude, neg. longitude
--------|------------|-------------------
000     |    00      |         00        

#### Minute bitmask ( 3600 + 127 = 3727 words needed,  fits in 12 bits)

Version |Not-assigned
--------|------------
000     |    0000         

#### Seconds and tenths bitmask (3600 + 1024 = 4624 words needed, fits in 13 bits)

Version |Tenths of a second
--------|-------------------
000     |000 0000
