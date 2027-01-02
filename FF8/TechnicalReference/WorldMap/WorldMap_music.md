---
layout: default
parent: WorldMap
title: WorldMap Music
permalink: /technical-reference/worldmap/worldmap-music/
---

The files music0.obj to music5.obj each hold a music (AKAO) and its instruments. A file starts with two offsets: the music, then the instruments. The game has room for a file of 256,000 bytes.

| File       | Track | Music                                              |
|------------|-------|----------------------------------------------------|
| music0.obj | 41    | Blue Fields, the usual music of the world map      |
| music1.obj | 24    | SeeD                                               |
| music2.obj | 81    | Chocobo                                            |
| music3.obj | 35    | Ride theme, also used for the trains               |
| music4.obj | 59    | Action music                                       |
| music5.obj | 89    | Ride On, the theme of the Ragnarok                 |

The track is the number the field scripts and the world map use: the AKAO number of the music minus 1.
