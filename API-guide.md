> Note that the api key used in these examples will not work as they are generated randomly on initial migration of the database

***

### API index page
Path: `/api/`

Shows you your api key


***

### API schema
Path: `/api/docs`

Lists the names of all models and meta table entries


***

### Query an object by id
Path: `/api/<key>/query/<model>/<int:id>`

`<key>` = your api key

`<model>` = name of model (eg. species, taxonomy, trait, publication, population, matrix)

`<int:id>` = id of object (eg. 3)

Example: `/api/37176eb16a09a5ec3ae5a29d69d8118c/query/species/1`

Response: 
```
{
  "data": {
    "number_populations": 1, 
    "populations": [
      {
        "data": {
          "country": null, 
          "ecoregion": null, 
          "matrices_len": 1, 
          "population_name": null
        }, 
        "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/populations/1"
      }
    ], 
    "species_accepted": "Abies_balsamea", 
    "species_common": "Balsam Fir", 
    "species_gisd_status": false, 
    "taxonomy": {
      "data": {
        "authority": null, 
        "family": "Pinaceae", 
        "genus": "Abies"
      }, 
      "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/taxonomies/1"
    }, 
    "traits": [
      {
        "data": {
          "angio_gymno": {
            "data": {
              "angio_gymno_name": "Gymnosperm"
            }, 
            "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/angio_gymno/2"
          }, 
          "dicot_monoc": null, 
          "organism_type": {
            "data": {
              "type_name": "Tree"
            }, 
            "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/organism_types/11"
          }, 
          "reproductive_repetition": null, 
          "species": "Abies_balsamea"
        }, 
        "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/traits/1"
      }
    ]
  }, 
  "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/species/1"
}
```

***

### Filter objects by fields and values
Path: `/api/<key>/query/<model>/<filters>/all`

`<key>` = your api key

`<model>` = name of model (eg. species, taxonomy, trait, publication, population, matrix)

`<filters>` = Filters for the objects you are are querying, these take the format of `field=value&field2=value2`. This is not case sensitive.

Example: `/api/37176eb16a09a5ec3ae5a29d69d8118c/query/species/species_accepted=cheirolophus_metlesicsii/all`

Response: 
```
{
  "species": [
    {
      "data": {
        "number_populations": 1, 
        "populations": [
          {
            "data": {
              "country": "ESP", 
              "ecoregion": {
                "data": {
                  "ecoregion_code": "MED", 
                  "ecoregion_description": "Mediterranean forests, woodlands and scrubs"
                }, 
                "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/ecoregions/12"
              }, 
              "matrices_len": 6, 
              "population_name": "Barranco de Anavingo"
            }, 
            "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/populations/605"
          }
        ], 
        "species_accepted": "Cheirolophus_metlesicsii", 
        "species_common": null, 
        "species_gisd_status": false, 
        "taxonomy": {
          "data": {
            "authority": null, 
            "family": "Compositae", 
            "genus": "Cheirolophus"
          }, 
          "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/taxonomies/226"
        }, 
        "traits": [
          {
            "data": {
              "angio_gymno": {
                "data": {
                  "angio_gymno_name": "Angiosperm"
                }, 
                "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/angio_gymno/1"
              }, 
              "dicot_monoc": {
                "data": {
                  "dicot_monoc_name": "Eudicot"
                }, 
                "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/dicot_monoc/1"
              }, 
              "organism_type": {
                "data": {
                  "type_name": "Herbaceous perennial"
                }, 
                "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/organism_types/6"
              }, 
              "reproductive_repetition": null, 
              "species": "Cheirolophus_metlesicsii"
            }, 
            "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/traits/226"
          }
        ]
      }, 
      "request_url": "/api/37176eb16a09a5ec3ae5a29d69d8118c/query/species/226"
    }
  ]
}
```



