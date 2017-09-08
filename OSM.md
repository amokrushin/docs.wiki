# OSRM

https://www.digitalocean.com/community/tutorials/how-to-set-up-an-osrm-server-on-ubuntu-14-04

```
wget http://data.gis-lab.info/osm_dump/dump/latest/RU.osm.pbf
dc run --rm osrm osrm-extract -p /opt/car.lua /data/RU.osm.pbf
dc run --rm osrm osrm-contract /data/RU.osrm
```

# Overpass

https://habrahabr.ru/post/320562/


# Tools

* [osmconvert](https://wiki.openstreetmap.org/wiki/Osmconvert)
* [osmfilter](https://wiki.openstreetmap.org/wiki/Osmfilter)
* [osmosis](http://wiki.openstreetmap.org/wiki/Osmosis)

## Границы

https://github.com/nextgis/osmdump_poly

## Stats

```
[info] Input file: /data/RU.osrm                                                                                                                                [11/315]
[info] Threads: 8
[info] Reading node weights.
[info] Done reading node weights.
[info] Loading edge-expanded graph representation
[info] merged 23540 edges out of 54759638
[info] initializing node priorities... ok.
[info] preprocessing 12316772 (89.9632%) nodes...
[info] . 10% . 20% . 30% . 40% . 50% . 60% .[renumbered] 70% . 80% . 90%
[info] Getting edges of minimized graph . 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] initializing node priorities... ok.
[info] preprocessing 1340317 (9.78983%) nodes...
[info] [renumbered]. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Getting edges of minimized graph . 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] initializing node priorities... ok.
[info] preprocessing 1340317 (9.78983%) nodes...
[info] [renumbered]. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Getting edges of minimized graph . 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] initializing node priorities... ok.
[info] preprocessing 1340317 (9.78983%) nodes...
[info] [renumbered]. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Getting edges of minimized graph . 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] initializing node priorities... ok.
[info] preprocessing 1340317 (9.78983%) nodes...
[info] [renumbered]. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Getting edges of minimized graph . 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Contracted graph has 70949869 edges.
[info] Contraction took 15434.9 sec
[info] Preprocessing : 15444.9 seconds
[info] finished preprocessing
[info] RAM: peak bytes used: 4965863424
```
