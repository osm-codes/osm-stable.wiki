Carga de dados brutos a partir da Wikidata.

[Exemplo de query SparQL](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3Fof%20%3FofLabel%20%3Fosm_id%20%3Flatlong%0AWHERE%20%0A%7B%20VALUES%20%28%3Fitem%29%20%7B%0A%20%20%20%20%20%20%20%28wd%3AQ112031%29%20%20%28wd%3AQ492528%29%20%20%28wd%3AQ2551133%29%20%28wd%3AQ111989%29%20%20%28wd%3AQ747221%29%20%0A%20%20%20%20%20%20%20%28wd%3AQ1552897%29%20%28wd%3AQ1355642%29%20%28wd%3AQ1475374%29%20%28wd%3AQ516835%29%20%20%28wd%3AQ2608046%29%20%0A%20%20%20%20%20%20%20%28wd%3AQ6430079%29%20%28wd%3AQ499598%29%20%20%28wd%3AQ494882%29%20%20%28wd%3AQ497472%29%20%20%28wd%3AQ494877%29%20%0A%20%20%20%20%20%20%20%28wd%3AQ499009%29%20%20%28wd%3AQ497019%29%20%20%28wd%3AQ499620%29%20%20%28wd%3AQ2721025%29%20%28wd%3AQ1895853%29%20%0A%20%20%20%20%20%20%20%28wd%3AQ494874%29%20%20%28wd%3AQ494726%29%20%0A%20%20%7D%0A%20%20%3Fitem%20wdt%3AP31%20%3Fof.%0A%20%20%3Fitem%20wdt%3AP402%20%3Fosm_id.%0A%20%20%3Fitem%20wdt%3AP625%20%3Flatlong.%0A%0A%20%0A%20%20SERVICE%20wikibase%3Alabel%20%20%7B%20%0A%20%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22.%0A%20%20%7D%0A%7D) para resgatar dados de Cabo Verde:
```sparql
SELECT ?item ?itemLabel ?of ?ofLabel ?osm_id ?latlong
WHERE { VALUES (?item) {
       (wd:Q112031)  (wd:Q492528)  (wd:Q2551133) (wd:Q111989)  (wd:Q747221) 
       (wd:Q1552897) (wd:Q1355642) (wd:Q1475374) (wd:Q516835)  (wd:Q2608046) 
       (wd:Q6430079) (wd:Q499598)  (wd:Q494882)  (wd:Q497472)  (wd:Q494877) 
       (wd:Q499009)  (wd:Q497019)  (wd:Q499620)  (wd:Q2721025) (wd:Q1895853) 
       (wd:Q494874)  (wd:Q494726) 
  }
  ?item wdt:P31 ?of.
  ?item wdt:P402 ?osm_id.
  ?item wdt:P625 ?latlong.
  SERVICE wikibase:label  { 
     bd:serviceParam wikibase:language "pt,[AUTO_LANGUAGE]".
  }
}
```
Para fins de prospecção pode-se adotar o país ou região geográfica, acrescentando restrições se forem muitos items. Exemplo de [consulta retornando poucos itens](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%0AWHERE%20%7B%0A%20%20%3Fitem%20wdt%3AP706%20wd%3AQ108448.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22pt-BR%2Cpt%2Ces%2Cen%2C%5BAUTO_LANGUAGE%5D%22.%20%7D%0A%7D%0AORDER%20BY%20%3FitemLabel%20):
```sparql
SELECT ?item ?itemLabel 
WHERE {
  ?item wdt:P706 wd:Q108448.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "pt-BR,pt,es,en,[AUTO_LANGUAGE]". }
}
ORDER BY ?itemLabel 
```

