You can contribute your translation via GitHub.

### Step 1: Fork the repository
1. Log in to your GitHub account.
2. Press `Fork` button on top right on the [repository page](https://github.com/berict/Tapad).
3. Clone the forked repository on your workspace.

### Step 2: Add translation
1. Navigate to `app/src/main/res/`
2. Copy the `values-template` folder to `values-countrycode`
3. Find your language in the chart below and replace the `countrycode` to your 2 character language code.
4. Edit the strings in `presets.xml` and `strings.xml` in copied folder.

**IMPORTANT**: Pull requests not following translation outlines (in each xml files) will not be accepted.

#### Translation example
`<string name="info_berict_action_title">Support Development</string>`

will be changed to

`<string name="info_berict_action_title">Translation</string>`

**IMPORTANT**: If you change the attribute `name`, your pull request will not be accepted.

### Step 3: Make pull request
1. Push your translations to your repository.
2. Go to `Pull requests` tab and click `New pull request`
3. Create your pull request.

**Tip**: Normally your pull requests will be revised in 2-3 days.

#### ISO Language Codes
| Language Code | Language                                                                             |
|:----:|----------------------------------------------------------------------------------|
| aa | Afar                                                                             |
| ab | Abkhazian                                                                        |
| ae | Avestan                                                                          |
| af | Afrikaans                                                                        |
| ak | Akan                                                                             |
| am | Amharic                                                                          |
| an | Aragonese                                                                        |
| ar | Arabic                                                                           |
| as | Assamese                                                                         |
| av | Avaric                                                                           |
| ay | Aymara                                                                           |
| az | Azerbaijani                                                                      |
| ba | Bashkir                                                                          |
| be | Belarusian                                                                       |
| bg | Bulgarian                                                                        |
| bh | Bihari languages                                                                 |
| bm | Bambara                                                                          |
| bi | Bislama                                                                          |
| bn | Bengali                                                                          |
| bo | Tibetan                                                                          |
| br | Breton                                                                           |
| bs | Bosnian                                                                          |
| ca | Catalan; Valencian                                                               |
| ce | Chechen                                                                          |
| ch | Chamorro                                                                         |
| co | Corsican                                                                         |
| cr | Cree                                                                             |
| cs | Czech                                                                            |
| cu | Church Slavic; Old Slavonic; Church Slavonic; Old Bulgarian; Old Church Slavonic |
| cv | Chuvash                                                                          |
| cy | Welsh                                                                            |
| da | Danish                                                                           |
| de | German                                                                           |
| dv | Divehi; Dhivehi; Maldivian                                                       |
| dz | Dzongkha                                                                         |
| ee | Ewe                                                                              |
| el | Greek, Modern (1453-)                                                            |
| en | English                                                                          |
| eo | Esperanto                                                                        |
| es | Spanish; Castilian                                                               |
| et | Estonian                                                                         |
| eu | Basque                                                                           |
| fa | Persian                                                                          |
| ff | Fulah                                                                            |
| fi | Finnish                                                                          |
| fj | Fijian                                                                           |
| fo | Faroese                                                                          |
| fr | French                                                                           |
| fy | Western Frisian                                                                  |
| ga | Irish                                                                            |
| gd | Gaelic; Scottish Gaelic                                                          |
| gl | Galician                                                                         |
| gn | Guarani                                                                          |
| gu | Gujarati                                                                         |
| gv | Manx                                                                             |
| ha | Hausa                                                                            |
| he | Hebrew                                                                           |
| hi | Hindi                                                                            |
| ho | Hiri Motu                                                                        |
| hr | Croatian                                                                         |
| ht | Haitian; Haitian Creole                                                          |
| hu | Hungarian                                                                        |
| hy | Armenian                                                                         |
| hz | Herero                                                                           |
| ia | Interlingua (International Auxiliary Language Association)                       |
| id | Indonesian                                                                       |
| ie | Interlingue; Occidental                                                          |
| ig | Igbo                                                                             |
| ii | Sichuan Yi; Nuosu                                                                |
| ik | Inupiaq                                                                          |
| io | Ido                                                                              |
| is | Icelandic                                                                        |
| it | Italian                                                                          |
| iu | Inuktitut                                                                        |
| ja | Japanese                                                                         |
| jv | Javanese                                                                         |
| ka | Georgian                                                                         |
| kg | Kongo                                                                            |
| ki | Kikuyu; Gikuyu                                                                   |
| kj | Kuanyama; Kwanyama                                                               |
| kk | Kazakh                                                                           |
| kl | Kalaallisut; Greenlandic                                                         |
| km | Central Khmer                                                                    |
| kn | Kannada                                                                          |
| ko | Korean                                                                           |
| kr | Kanuri                                                                           |
| ks | Kashmiri                                                                         |
| ku | Kurdish                                                                          |
| kv | Komi                                                                             |
| kw | Cornish                                                                          |
| ky | Kirghiz; Kyrgyz                                                                  |
| la | Latin                                                                            |
| lb | Luxembourgish; Letzeburgesch                                                     |
| lg | Ganda                                                                            |
| li | Limburgan; Limburger; Limburgish                                                 |
| ln | Lingala                                                                          |
| lo | Lao                                                                              |
| lt | Lithuanian                                                                       |
| lu | Luba-Katanga                                                                     |
| lv | Latvian                                                                          |
| mg | Malagasy                                                                         |
| mh | Marshallese                                                                      |
| mi | Maori                                                                            |
| mk | Macedonian                                                                       |
| ml | Malayalam                                                                        |
| mn | Mongolian                                                                        |
| mr | Marathi                                                                          |
| ms | Malay                                                                            |
| mt | Maltese                                                                          |
| my | Burmese                                                                          |
| na | Nauru                                                                            |
| nb | Bokmål, Norwegian; Norwegian Bokmål                                              |
| nd | Ndebele, North; North Ndebele                                                    |
| ne | Nepali                                                                           |
| ng | Ndonga                                                                           |
| nl | Dutch; Flemish                                                                   |
| nn | Norwegian Nynorsk; Nynorsk, Norwegian                                            |
| no | Norwegian                                                                        |
| nr | Ndebele, South; South Ndebele                                                    |
| nv | Navajo; Navaho                                                                   |
| ny | Chichewa; Chewa; Nyanja                                                          |
| oc | Occitan (post 1500); Provençal                                                   |
| oj | Ojibwa                                                                           |
| om | Oromo                                                                            |
| or | Oriya                                                                            |
| os | Ossetian; Ossetic                                                                |
| pa | Panjabi; Punjabi                                                                 |
| pi | Pali                                                                             |
| pl | Polish                                                                           |
| ps | Pushto; Pashto                                                                   |
| pt | Portuguese                                                                       |
| qu | Quechua                                                                          |
| rm | Romansh                                                                          |
| rn | Rundi                                                                            |
| ro | Romanian; Moldavian; Moldovan                                                    |
| ru | Russian                                                                          |
| rw | Kinyarwanda                                                                      |
| sa | Sanskrit                                                                         |
| sc | Sardinian                                                                        |
| sd | Sindhi                                                                           |
| se | Northern Sami                                                                    |
| sg | Sango                                                                            |
| si | Sinhala; Sinhalese                                                               |
| sk | Slovak                                                                           |
| sl | Slovenian                                                                        |
| sm | Samoan                                                                           |
| sn | Shona                                                                            |
| so | Somali                                                                           |
| sq | Albanian                                                                         |
| sr | Serbian                                                                          |
| ss | Swati                                                                            |
| st | Sotho, Southern                                                                  |
| su | Sundanese                                                                        |
| sv | Swedish                                                                          |
| sw | Swahili                                                                          |
| ta | Tamil                                                                            |
| te | Telugu                                                                           |
| tg | Tajik                                                                            |
| th | Thai                                                                             |
| ti | Tigrinya                                                                         |
| tk | Turkmen                                                                          |
| tl | Tagalog                                                                          |
| tn | Tswana                                                                           |
| to | Tonga (Tonga Islands)                                                            |
| tr | Turkish                                                                          |
| ts | Tsonga                                                                           |
| tt | Tatar                                                                            |
| tw | Twi                                                                              |
| ty | Tahitian                                                                         |
| ug | Uighur; Uyghur                                                                   |
| uk | Ukrainian                                                                        |
| ur | Urdu                                                                             |
| uz | Uzbek                                                                            |
| ve | Venda                                                                            |
| vi | Vietnamese                                                                       |
| vo | Volapük                                                                          |
| wa | Walloon                                                                          |
| wo | Wolof                                                                            |
| xh | Xhosa                                                                            |
| yi | Yiddish                                                                          |
| yo | Yoruba                                                                           |
| za | Zhuang; Chuang                                                                   |
| zh | Chinese                                                                          |
| zu | Zulu                                                                             |