## bin/matrix-creation.js
```
 ~/Dev/invi.sible.link/campaigns/krgotrex DEBUG=* node bin/matrix-creation.js 
[
  {
    "distance": 0,
    "square": [
      0,
      0
    ],
    "left": 13.428,
    "bottom": 52.493,
    "right": 13.43,
    "top": 52.495,
    "day": 1
  },
```

output: a JSON file usable by the next script in the pipeline. The output produced represent the X,Y coordinates  of the area around the starting point (for us, is the Google campus, for you: change the variable `rootOfEvil`. This produces a map of 7x7 blocks, each of them, would be called in this page as **area-block**

**You have to**: save the output in `config/fetchmap.json`

## bin/osmfetch.js

This command fetch OSM API using one of the object inside of `config/fetchmap.json`, in the example below, --iteration 6 means we are using the object 6. Please note: if you query an area without any website attribute, you'll not get anything. if you have area too big, you'll have a limit of XML nodes from OSM api.

```
~/Dev/invi.sible.link/campaigns/krgotrex DEBUG=* bin/osmfetch.js --iteration 6
  osmfetch Building destination path, osm and 6 +0ms
  osmfetch checking if destination osm/6 exists +2ms
  osmfetch creating osm/6 +4ms
  osmfetch Reading locationmap config/fetchmap.json +2ms
  lib:various Retrieved 49 objects from config/fetchmap.json +0ms
  osmfetch Getting URL: https://api.openstreetmap.org/api/0.6/map?bbox=13.428,52.489,13.43,52.491 +3ms
  osmfetch Saving 258396 XML from OSM in osm/6/osm-output.xml +1s
  osmfetch Retireved 1016 nodes +63ms
  osmfetch looking in 130 notes with tag +2ms
  osmfetch -> Adding http://www.stadtentwicklung.berlin.de/bauen/brunnen/de/neu/01.shtml | Fritz-Reuter-Brunnen | null | fountain +1ms
  osmfetch -> Adding http://damensalon-berlin.blogspot.com/ | Damen-Salon | Reuterstraße | pub +0ms
  osmfetch -> Adding http://www.kauzundkiebitz.de | Kauz & Kiebitz | Reuterstraße | pub +1ms
  osmfetch -> Adding http://www.goldberg-bar.de/ | Goldberg | Reuterstraße | restaurant +0ms
  osmfetch -> Adding http://www.crop-cosecha.de/ | Crop Cosecha | null | clothes +0ms
  osmfetch -> Adding http://www.standard-saubere-sachen.de/ | standard saubere sachen | Reuterstraße | clothes +0ms
  osmfetch Saving 6 sites on osm/6/selected-shops.json +1ms
  lib:csv register in `sites` of http://www.stadtentwicklung.berlin.de/bauen/brunnen/de/neu/01.shtml +1s
  lib:mongo:read read in sites by {"id":"5bc41e4c3aecb5f3a874e47534b4a84561aaf1db"} sort by {} got 0 results +22ms
  lib:csv register in `sites` of http://www.standard-saubere-sachen.de/ +10ms
  lib:mongo:read read in sites by {"id":"9ecf36804edf15fb63d362cbb54c047d69dd1f45"} sort by {} got 0 results +2ms
  lib:csv register in `sites` of http://www.crop-cosecha.de/ +3ms
  lib:mongo:read read in sites by {"id":"f7044ca9ee9064ee122c5628bfc3926f746ff9cd"} sort by {} got 0 results +2ms
  lib:csv register in `sites` of http://www.goldberg-bar.de/ +2ms
  lib:mongo:read read in sites by {"id":"ee13036cdd420a859a1f1f9929ed5ee7fc5cb6be"} sort by {} got 1 results +2ms
  lib:csv register in `sites` of http://www.kauzundkiebitz.de +0ms
  lib:mongo:read read in sites by {"id":"61289bb788afa071f3ffb9e39bf79195aabde10a"} sort by {} got 0 results +2ms
  lib:csv register in `sites` of http://damensalon-berlin.blogspot.com/ +2ms
  lib:mongo:read read in sites by {"id":"a715bd165491fee170be607f6c74c7843deeed3f"} sort by {} got 1 results +1ms
  osmfetch Saved in database 4 new sites, checked with frequency of 5 +51ms
```

Output:

```
~ /invi.sible.link/campaigns/krgotrex ls -l osm/6/
total 260
-rw-rw-r-- 1 oo oo 258494 Out 30 10:16 osm-output.xml
-rw-rw-r-- 1 oo oo   1159 Out 30 10:16 selected-shops.json
```
And the .json file matter for us:
```
~/Dev/invi.sible.link/campaigns/krgotrex more osm/6/selected-shops.json 
[
  {
    "site": "http://www.stadtentwicklung.berlin.de/bauen/brunnen/de/neu/01.shtml",
    "address": null,
    "kind": "fountain",
    "name": "Fritz-Reuter-Brunnen",
    "lat": "52.4892715",
    "lon": "13.4298862"
  },
  {
    "site": "http://damensalon-berlin.blogspot.com/",
    "address": "Reuterstraße",
    "kind": "pub",
    "name": "Damen-Salon",
    "lat": "52.4909171",
    "lon": "13.4292557"
  },
```
The `site` is the URL which would be analyzed and the `lat` `lon` represent the marked in the map.

### site effect

The last command, also add in mongodb of the [invi.sible.link framework](https://invi.sible.link/final-report), and schedule if the proper software are running, it would do the analysis. Check some of the documentation 

# And this build:

A system which query periodically OpenStreetMap, and fetch website from an area.
the center of this area is the Berlin Google Campus. Then, analyzes the trackers of said websites.

The website [kreuzberg.google.tracking.exposed](https://kreuzberg.google.tracking.exposed) is the representation of this [git repository](https://github.com/tracking-exposed/krgotrex).

From OpenStreetMap the websites are retrieved, and then analyzed with the [invi.sible.link framework](https://invi.sible.link/final-report), it computes an analysis of third-party trackers. We use this results to do a campaign explaining third-party tracking.