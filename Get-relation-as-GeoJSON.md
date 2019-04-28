1. Obter osm_rel_id na [Wikidata P402](https://www.wikidata.org/wiki/Property:P402) do município  (exemplo [osm.org/relation/535774](https://www.openstreetmap.org/relation/535774))

2. gravar em 
2. rodar [osm-relations.js](https://peteris.rocks/blog/openstreetmap-administrative-boundaries-in-geojson/) conforme descrito. Origem em http://polygons.openstreetmap.fr/get_geojson.py?id=535774&params=0

(chamar com `node lix.js osm.relations.txt xx.out`)

```js
var request = require('request')
var async = require('async')
var fs = require('fs')

var inputFile = process.argv[2]
var outputFile = process.argv[3]

var data = {}
var relations = fs.readFileSync(inputFile).toString().split('\n').map(line => line.split(';'))
if (relations[relations.length-1][0]=='') relations.pop();

var queue = async.queue(osm2geojson, 1)
queue.drain = save
queue.push(relations)

function osm2geojson(array, cb) {
  var [name, id] = array
  console.log(name, id)

  request('http://polygons.openstreetmap.fr/get_geojson.py?id=' + id + '&params=0', (err, res, body) => {
    if (err) return cb(err)
    if (body == 'None\n') return cb()
    data[id] = { id: id, name: name, geo: JSON.parse(body) }
    cb()
  })
}

function save() {
  var geojson = { "type": "FeatureCollection", "features": [] }
  for (var id in data) {
    var region = data[id]
    geojson.features.push({
      "type": "Feature", 
      "properties": {
        "osm-relation-id": region.id,
        "name": region.name
      },
      "geometry": region.geo.geometries[0]
    })
  }
  fs.writeFileSync(outputFile, JSON.stringify(geojson, null, 2))
}
```