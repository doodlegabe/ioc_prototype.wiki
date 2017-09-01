# Content Types Prototype 1

## Users

Basic user entity.
```
USER-[r:IS_ON_A_QUEST_FROM]->QUEST
USER-[r:CREATED]->WORK
USER-[r:IS_PARTICIPATING_IN]->SUGGESTION
USER-[r:OWNS_THIS_BOOK]->NOTEBOOK
USER-[r:UPLOADED]->IMAGE
```
### Sample
```
{
  "lastName": "Cancan",
  "firstName": "Carrie",
  "password": "a239aff6851c5f650ce87ed43587dffad3dd9f7fe1648dd9e0a36f31a67c619f",
  "api_key": "c3f1b466728556f00d05",
  "id": "1c848299-8488-4e11-93df-40bcc61ea306",
  "email": "carrie@testuser.com",
  "bio": "This is all about me.",
  "avatar": "http://res.cloudinary.com/hpvmvlpcu/image/upload/v1504269769/hfjiiz4fwwrywvmigzez.jpg"
}
```

## Notebooks
Notebooks contain works and correspond to the physical Moleskine product. A three-name notebook can be generated in the future with Moleskine-equse vocabulary.
```
NOTEBOOK-[r:CURRENT_NOTEBOOK_OF]->(USER)
```
### Sample
```
{
  "how": "List of things I want to accomplish",
  "name3": "Fallow",
  "id": "be14ea46-a0c8-4a69-ae42-ed5107f972ff",
  "name2": "Nectar",
  "name1": "Carpet",
  "when": "2017-07-18T04:00:00.000Z"
}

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
### Sample
```
{
  "id": "4faaa22a-93ef-4c1c-a999-ad00725923f3"
}
```

## Suggestions
Suggestions are created by matching the ontology of a schemata. The reason are separated from Quests is preserve the individual relationship (completion target date) to users.
```
SUGGESTION-[r:CAME_FROM_THIS_MEANING]->MEANING
```
### Sample
```
{
  "id": "c8dbcceb-c9c4-4805-8c5c-08a01f1a6f61",
  "prompt": "Draw a portrait of Snoop Dogg"
}
```

## Schemata
Schemata are the base classifications and currently hard coded in `ioc_seed.js`. In future iterations this should be replaced by Natural Language determinations from the AI, hence the temporary column relation.

### Sample
```
{
  "id": "436ddc12-9b45-4299-8ec8-f7c130662197",
  "schemaName": "person"
}
```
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
### Sample
```
{
  "goalDate": "2017-08-10T18:26:59.321Z",
  "hidden": false,
  "statement": "",
  "id": "5c7a9fc0-c00d-47ee-9c0a-ee7119364ff1",
  "completed": false,
  "startDate": "2017-08-10T18:27:04.360Z"
}
```

## Tags
Tags are words derived from visual recognition classifications of images. 

### Sample
```
{
  "id": "7d6b0d68-9992-4819-9bfb-a81eeb86d799",
  "word": "comb",
  "ontology": "{\n  \"results\":[{\n    \"uri\":\"http://dbpedia.org/resource/Windows_7\",\n    \"label\":\"Windows 7\",\n    \"description\":\"Windows 7 is the current release of Microsoft Windows, a series of operating systems produced by Microsoft for use on personal computers, including home and business desktops, laptops, netbooks, tablet PCs, and media center PCs. Windows 7 was released to manufacturing on July 22, 2009, and reached general retail availability worldwide on October 22, 2009, less than three years after the release of its predecessor, Windows Vista.\",\n    \"refCount\":910,\n    \"classes\":[],\n    \"categories\":[{\n      \"uri\":\"http://dbpedia.org/resource/Category:Windows_7\",\n      \"label\":\"Windows 7\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Article_Feedback_5_Additional_Articles\",\n      \"label\":\"Article Feedback 5 Additional Articles\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:2009_software\",\n      \"label\":\"2009 software\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Windows_NT\",\n      \"label\":\"Windows NT\"\n    }],\n    \"templates\":[],\n    \"redirects\":[]\n  },{\n    \"uri\":\"http://dbpedia.org/resource/Sean_Combs\",\n    \"label\":\"Sean Combs\",\n    \"description\":\"Sean John Combs (born November 4, 1969), also known by his stage names Diddy and P. Diddy, is an American rapper, singer, record producer, actor, and entrepreneur. He was originally known as Puff Daddy and then as P. Diddy (Puff and Puffy have been used as nicknames, but never as recording names). In August 2005, he changed his stage name to simply \\\"Diddy\\\", but continues to use the name P. Diddy in the UK as the result of a lawsuit.\",\n    \"refCount\":909,\n    \"classes\":[{\n      \"uri\":\"http://dbpedia.org/ontology/MusicalArtist\",\n      \"label\":\"musical artist\"\n    },{\n      \"uri\":\"http://dbpedia.org/ontology/Artist\",\n      \"label\":\"artist\"\n    },{\n      \"uri\":\"http://dbpedia.org/ontology/Person\",\n      \"label\":\"person\"\n    },{\n      \"uri\":\"http://www.w3.org/2002/07/owl#Thing\",\n      \"label\":\"owl#Thing\"\n    },{\n      \"uri\":\"http://dbpedia.org/ontology/Agent\",\n      \"label\":\"agent\"\n    },{\n      \"uri\":\"http://xmlns.com/foaf/0.1/Person\",\n      \"label\":\"http://xmlns.com/foaf/0.1/ person\"\n    },{\n      \"uri\":\"http://schema.org/MusicGroup\",\n      \"label\":\"music group\"\n    },{\n      \"uri\":\"http://schema.org/Person\",\n      \"label\":\"person\"\n    }],\n    \"categories\":[{\n      \"uri\":\"http://dbpedia.org/resource/Category:Grammy_Award_winners\",\n      \"label\":\"Grammy Award winners\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:People_from_Harlem\",\n      \"label\":\"People from Harlem\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African-American_fashion_designers\",\n      \"label\":\"African-American fashion designers\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Actors_from_New_York_City\",\n      \"label\":\"Actors from New York City\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:People_from_Alpine,_New_Jersey\",\n      \"label\":\"People from Alpine, New Jersey\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African_American_record_producers\",\n      \"label\":\"African American record producers\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:1969_births\",\n      \"label\":\"1969 births\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African_American_rappers\",\n      \"label\":\"African American rappers\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African-American_businesspeople\",\n      \"label\":\"African-American businesspeople\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:American_dance_musicians\",\n      \"label\":\"American dance musicians\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Bad_Boy_Records_artists\",\n      \"label\":\"Bad Boy Records artists\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Rappers_from_New_York_City\",\n      \"label\":\"Rappers from New York City\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:American_music_video_directors\",\n      \"label\":\"American music video directors\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:American_hip_hop_record_producers\",\n      \"label\":\"American hip hop record producers\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Living_people\",\n      \"label\":\"Living people\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Businesspeople_from_New_York_City\",\n      \"label\":\"Businesspeople from New York City\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Participants_in_American_reality_television_series\",\n      \"label\":\"Participants in American reality television series\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Businesspeople_in_fashion\",\n      \"label\":\"Businesspeople in fashion\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Howard_University_alumni\",\n      \"label\":\"Howard University alumni\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:People_from_Westchester_County,_New_York\",\n      \"label\":\"People from Westchester County, New York\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African-American_film_actors\",\n      \"label\":\"African-American film actors\"\n    }],\n    \"templates\":[],\n    \"redirects\":[]\n  },{\n    \"uri\":\"http://dbpedia.org/resource/Homestar_Runner\",\n    \"label\":\"Homestar Runner\",\n    \"description\":\"Homestar Runner is a Flash animated internet cartoon series. It mixes surreal humor with references to retro pop culture, notably video games, classic television, and popular music. The cartoons are normally centered on the title character, Homestar Runner. However, a series titled Strong Bad Email or sbemail, in which another main character, Strong Bad, answers emails from viewers, is the most popular and prominent feature of the site.\",\n    \"refCount\":214,\n    \"classes\":[],\n    \"categories\":[{\n      \"uri\":\"http://dbpedia.org/resource/Category:Internet_properties_established_in_2000\",\n      \"label\":\"Internet properties established in 2000\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Comedy_websites\",\n      \"label\":\"Comedy websites\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Internet_memes\",\n      \"label\":\"Internet memes\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Animated_internet_series\",\n      \"label\":\"Animated internet series\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:American_websites\",\n      \"label\":\"American websites\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Web_humor\",\n      \"label\":\"Web humor\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Flash_cartoons\",\n      \"label\":\"Flash cartoons\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Websites_about_animation\",\n      \"label\":\"Websites about animation\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Web_Cartoonists'_Choice_Award_winners\",\n      \"label\":\"Web Cartoonists' Choice Award winners\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Video_podcasts\",\n      \"label\":\"Video podcasts\"\n    }],\n    \"templates\":[],\n    \"redirects\":[]\n  },{\n    \"uri\":\"http://dbpedia.org/resource/Afro\",\n    \"label\":\"Afro\",\n    \"description\":\"Afro, sometimes shortened to 'fro and also known as a \\\"natural\\\", is a hairstyle worn naturally by people with lengthy kinky hair texture or specifically styled in such a fashion by individuals with naturally curly or straight hair. The hairstyle is created by combing the hair away from the scalp, allowing the hair to extend out from the head in a large, rounded shape, much like a halo, cloud or ball.\",\n    \"refCount\":189,\n    \"classes\":[],\n    \"categories\":[{\n      \"uri\":\"http://dbpedia.org/resource/Category:Hairstyles\",\n      \"label\":\"Hairstyles\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:1960s_fashion\",\n      \"label\":\"1960s fashion\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:1970s_fashion\",\n      \"label\":\"1970s fashion\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African_American_hair\",\n      \"label\":\"African American hair\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:African_culture\",\n      \"label\":\"African culture\"\n    }],\n    \"templates\":[],\n    \"redirects\":[]\n  },{\n    \"uri\":\"http://dbpedia.org/resource/Honeycomb\",\n    \"label\":\"Honeycomb\",\n    \"description\":\"A honeycomb is a mass of hexagonal wax cells built by honey bees in their nests to contain their larvae and stores of honey and pollen. Beekeepers may remove the entire honeycomb to harvest honey. Honey bees consume about 8.4 pounds (3.8 kg) of honey to secrete 1 pound (0.45 kg) of wax, so it makes economic sense to return the wax to the hive after harvesting the honey, commonly called \\\"pulling honey\\\" or \\\"robbing the bees\\\" by beekeepers.\",\n    \"refCount\":159,\n    \"classes\":[],\n    \"categories\":[{\n      \"uri\":\"http://dbpedia.org/resource/Category:Beekeeping\",\n      \"label\":\"Beekeeping\"\n    },{\n      \"uri\":\"http://dbpedia.org/resource/Category:Bees\",\n      \"label\":\"Bees\"\n    }],\n    \"templates\":[],\n    \"redirects\":[]\n  }]\n}"
}
```

## Locations
Not yet implemented, but will be a look up of place schema tags or meanings.

