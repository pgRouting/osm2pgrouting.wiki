| Feature |   Sub Feature  | Cycle |    Car   | Foot |
|:-------:|:--------------:|:-----:|:--------:|:----:|
|  Speed  |  Default Speed |   15  |          |      |
|         |  Walking Speed |   6   |          |   5  |
|         |       nil      |       | no limit |      |
|         |                |       |          |      |
| Highway |    cycleway    |   ds  |          |      |
|         |     primary    |   ds  |    65    |  ws  |
|         |  primary_link  |   ds  |    30    |  ws  |
|         |    secondary   |   ds  |    55    |  ws  |
|         | secondary_link |   ds  |    25    |  ws  |
|         |    tertiary    |   ds  |    40    |  ws  |
|         |  tertiary_link |   ds  |    20    |  ws  |
|         |   residential  |   ds  |          |  ws  |
|         |  unclassified  |   ds  |    25    |  ws  |
|         |  living_street |   ds  |    10    |  ws  |
|         |      road     |   ds  |     |  ws  |
|         |    service    |   ds  |  15 |  ws  |
|         |     track     |   ds  |     |  ws  |
|         |      path     |   ds  |     |  ws  |
|         |    motorway   |       |  90 |      |
|         | motorway_link |       |  45 |      |
|         |     trunk     |       |  85 |      |
|         |   trunk_link  |       |  40 |      |
|         |     ferry     |       |  5  |      |
|         |    movable    |       |  5  |      |
|         | shuttle_train |       |  10 |      |
|         |    default    |       |  10 |  ws  |
|         |     steps     |       |     |  ws  |
|         |   pedestrian  |       |     |  ws  |
|               |     footway     |       |     |    ws   |
|               |       pier      |       |     |    ws   |
|               |                 |       |     |         |
| Surface speed |     asphalt     |   ds  | nil |         |
|               |     concrete    |       | nil |         |
|               | concrete:plates |       | nil |         |
|               |  concrete:lanes |       | nil |         |
|               |      paved      |       | nil |         |
|               |      cement     |       |  80 |         |
|               |    compacted    |   10  |  80 |         |
|               |   fine_gravel   |   6   |  80 | Ws*0.75 |
|               |  paving_stones  |   10  |  80 |         |
|               |      metal      |       |  60 |         |
|               |      bricks     |       |  60 |         |