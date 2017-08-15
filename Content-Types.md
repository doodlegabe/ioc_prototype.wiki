# Content Types Prototype 1

## Users

Basic user entity.

* username/email
* firstName
* lastName
* password

Future iterations should include:

* Concept of account levels/permissions
* oAuth log in
* Likes
* Friends
* Following
```
USER-[r:IS_ON_A_QUEST_FROM]->QUEST
USER-[r:CREATED]->WORK
USER-[r:IS_PARTICIPATING_IN]->SUGGESTION
USER-[r:OWNS_THIS_BOOK]->NOTEBOOK
USER-[r:UPLOADED]->IMAGE
```

## Notebooks
Notebooks contain works and correspond to the physical Moleskine product. A three-name notebook can be generated in the future with Moleskine-equse vocabulary.
```
NOTEBOOK-[r:CURRENT_NOTEBOOK_OF]->(USER)
```

## Pages
Not currently implemented - but would be owned by notebooks and contain works. Page numbers correspond to the physical notebook as derived from OCR of the page number.

## Images
Photos snapped of Moleskine art from which all classifier information is derived. 
```
IMAGE-[r:ASSOCIATED_WITH]->TAG
```
### Sample
```
{
  "predominant": "{\"google\":[[\"gray\",48.9],[\"white\",15.9],[\"pink\",13],[\"black\",11.8],[\"teal\",4.1],[\"brown\",1.7]],\"cloudinary\":[[\"silver\",60.2],[\"pink\",13],[\"black\",11.8],[\"gray\",10.3]]}",
  "phash": "\"362a03f6f8158ecb\"",
  "signature": "798ff7fe2d9653628617b8d9b730cfb3693a3b25",
  "secure_url": "https://res.cloudinary.com/hpvmvlpcu/image/upload/v1502389616/cgvxcuvf02n3qphqe10l.jpg",
  "format": "jpg",
  "JFIFVersion": "{}",
  "classification": "\"{\\n    \\\"custom_classes\\\": 0,\\n    \\\"images\\\": [\\n        {\\n            \\\"classifiers\\\": [\\n                {\\n                    \\\"classes\\\": [\\n                        {\\n                            \\\"class\\\": \\\"rainbow\\\",\\n                            \\\"score\\\": 0.746\\n                        },\\n                        {\\n                            \\\"class\\\": \\\"Sunset\\\",\\n                            \\\"score\\\": 0.54\\n                        },\\n                        {\\n                            \\\"class\\\": \\\"sky\\\",\\n                            \\\"score\\\": 0.504\\n                        },\\n                        {\\n                            \\\"class\\\": \\\"tidal basin\\\",\\n                            \\\"score\\\": 0.5,\\n                            \\\"type_hierarchy\\\": \\\"/nature/tidal basin\\\"\\n                        },\\n                        {\\n                            \\\"class\\\": \\\"nature\\\",\\n                            \\\"score\\\": 0.501\\n                        },\\n                        {\\n                            \\\"class\\\": \\\"pink color\\\",\\n                            \\\"score\\\": 0.904\\n                        },\\n                        {\\n                            \\\"class\\\": \\\"azure color\\\",\\n                            \\\"score\\\": 0.752\\n                        }\\n                    ],\\n                    \\\"classifier_id\\\": \\\"default\\\",\\n                    \\\"name\\\": \\\"default\\\"\\n                }\\n            ],\\n            \\\"resolved_url\\\": \\\"http://res.cloudinary.com/hpvmvlpcu/image/upload/v1502389616/cgvxcuvf02n3qphqe10l.jpg\\\",\\n            \\\"source_url\\\": \\\"http://res.cloudinary.com/hpvmvlpcu/image/upload/v1502389616/cgvxcuvf02n3qphqe10l.jpg\\\"\\n        }\\n    ],\\n    \\\"images_processed\\\": 1\\n}\\n\"",
  "colors": "[[\"#D3BDBC\",31.5],[\"#D6889B\",13],[\"#BED0C6\",10.7],[\"#A3C5C4\",7.3],[\"#D5D7CB\",5.2],[\"#85BCC2\",4.1],[\"#778D8E\",3.3],[\"#0B0102\",2.6],[\"#8C7D7C\",2.5],[\"#141312\",1.9],[\"#7D8983\",1.7],[\"#885563\",1.7],[\"#000300\",1.4],[\"#2E3635\",1.2],[\"#162321\",1],[\"#72ABBA\",1],[\"#000206\",1],[\"#311B1F\",0.8],[\"#000706\",0.7],[\"#00080B\",0.6],[\"#5E8488\",0.6],[\"#878882\",0.6],[\"#020100\",0.5],[\"#BBA9B5\",0.5]]",
  "url": "http://res.cloudinary.com/hpvmvlpcu/image/upload/v1502389616/cgvxcuvf02n3qphqe10l.jpg",
  "grayscale": false,
  "original_filename": "images (3)",
  "width": 259,
  "id": "b2c4f849-3adb-4f68-acd9-e1e7febf8232",
  "illustration_score": 0.14096644520759583,
  "height": 194
}
```

## Works
Works are the combined metadata of the image and all its enrichments.

```
WORK-[r:DISPLAYS]->IMAGE
WORK-[r:IS_PART_OF_THIS_NOTEBOOK]->NOTEBOOK
```
## Suggestions
Suggestions are created by matching the ontology of a schemata. The reason are separated from Quests is preserve the individual relationship (completion target date) to users.
```
SUGGESTION-[r:CAME_FROM_THIS_MEANING]->MEANING
```

## Schemata
Schemata are the base classifications and currently hard coded in `ioc_seed.js`. In future iterations this should be replaced by Natural Language determinations from the AI.

## Meanings
Meanings are definitions of a word in a tag.
```
MEANING-[r:DERIVED_FROM]->TAG
```
### Sample:
```
{
  "lastUpdate": "new",
  "description": "The system of United States Numbered Highways (often called U.S. Routes or U.S. Highways) is an integrated system of roads and highways in the United States numbered within a nationwide grid. As these highways were coordinated among the states, they are infrequently referred to as Federal Highways, but they have always been maintained by state or local governments since their initial designation in 1926.",
  "id": "ff23206b-a153-4ed4-af6e-e9b447e161c9",
  "label": "United States Numbered Highways",
  "schemaName": "none"
}
```

## Journeys
Not yet implemented, but would store the pathway of exploration of suggestions, quests and works.

## Quests
Quests are the binding of a specific user to a suggestion and include a target goal date.
```
QUEST-[r:SUGGESTED_BY]->MEANING
```
## Tags
Tags are words derived from visual recognition classifications of images. 

## Locations
Not yet implemented, but will be a look up of place schema tags or meanings.
