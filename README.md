[Firmy](https://apify.com/jupri/firmy?fpr=data)

# Welcome To Firmy Scraper

![dont be sad readme is here](https://images.apifyusercontent.com/dnwgA8DF0Cb90q8FRY3JN3pV9GcfxX5z_IaY8PUb1YI/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0p1cHJpR0gvcmVzb3VyY2VzL21haW4vY2F0cy9jYXRmcmFtZS5wbmc.webp)

## 💼 About Firmy.cz

![](https://images.apifyusercontent.com/O7JHMFOcM8aykLF59xC8YTKZrqVBSLgys29WZ96h1zI/w:1800/cb:1/aHR0cHM6Ly93d3cuZmlybXkuY3ovaW1nL3N2Zy9sb2dvRmlybXkuc3Zn.webp)

**Seznam.cz** (or just *Seznam*, which means *list* in English) is a [web portal](https://en.wikipedia.org/wiki/Web_portal) and [search engine](https://en.wikipedia.org/wiki/Search_engine) in the [Czech Republic](https://en.wikipedia.org/wiki/Czech_Republic). Founded in 1996 by [Ivo Lukačovič](https://en.wikipedia.org/wiki/Ivo_Luka%C4%8Dovi%C4%8D) in [Prague](https://en.wikipedia.org/wiki/Prague) as the first web portal in the Czech Republic. Seznam started with a [search engine](https://en.wikipedia.org/wiki/Search_engine) and an internet version of [yellow pages](https://en.wikipedia.org/wiki/Yellow_pages). Today, Seznam runs almost 30 different web services and associated brands. Seznam had more than 6 million real users per month at the end of 2014.[[4]](https://en.wikipedia.org/wiki/Seznam.cz#cite_note-4) Among the most popular services, according to NetMonitor, are its homepage seznam.cz, email.cz, search.seznam.cz and its yellow pages firmy.cz.

## 💼 Tutorial

### 👉 Parameters

| Input | Type | Description |
| --- | --- | --- |
| `query` | ***string*** | Query, Search Terms or URL |
| `limit` | ***integer*** | Number of results (per-query) |

### 👉 Basic Usage

Search business

```
{ "query": "massage", "limit": 10 }
```

Autodetect Firmy URL for possible contents

```
{ "query": "https://www.firmy.com/?q=sponge bobs", "limit": 10 }
```

### 👉 Advanced Usage

***FIRMY Query Language (FQL) :***

```
[ [ <COMMAND:> | # | @ ] [ <NAME> | <ID> | <KEYWORD> ] [ / <SECTION> ] | <URL> ]
```

***Possible QUERY  values***

| Format | Example | Description |
| --- | --- | --- |
| **KEYWORD** | `square pants` | ***Search Anything*** |
| **<*LISTING_ID*>** | `13471952` | ***Scrape Listing Data*** |
| `/info` | `13471952/info` | Business detail info |
| `/reviews` | `13471952/reviews` | Business reviews |
| `/branches` | `13471952/branches` | Business branches |
| **https:<*URL*>** | `https://en.firmy.cz` | ***Start URL*** |
|  | `https://en.firmy.cz/?q=massage` |  |

## 💼 Input Examples

`... almost there ...`

## 💼 Output Examples

### 👉 Business

```
{
    "addr_city": "Karviná, Staré Město",
    "addr_house_num": "373/7",
    "addr_street": "Bohumínská",
    "addr_zip": "73301",
    "address": "Bohumínská 373/7, 733 01  Karviná, Staré Město",
    "anonymized": false,
    "average_review_percentage": 84.198,
    "can_have_request": true,
    "categoryWeights": [],
    "delivery_networks_data": {},
    "description": "Car and commercial vehicle service, body shop, tire shop, car rental, auto glass replacement, towing service, 3D geometry, air conditioning repair, chiptuning, insurance claim settlement, accident service. Inspections without loss of warranty. Sale of original BMW, Audi, VW parts, OZONE disinfection.",
    "enabled": true,
    "exact_match": false,
    "filters_name": [
        "Card payment",
        "Nonstop emergency"
    ],
    "gps_encode": "9q55IxWiOH",
    "gps_latitude": 49.86497497558594,
    "gps_longitude": 18.515583038330078,
    "has_opening_time": true,
    "id": 12845783,
    "images": [
        {
            "big": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg",
            "description": {
                "id": 991135,
                "metadata": {
                    "size": [
                        2592,
                        1726
                    ]
                },
                "source": "firmy_userweb",
                "type": "mphoto",
                "visits": 2055
            },
            "full": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,600,400,3,ffffff",
            "gallery": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,250,167,3,ffffff",
            "half": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,300,200,3,ffffff",
            "hintGallery": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,1200,900,1",
            "hintThumbMedium": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,600,400,3",
            "hintThumbSmall": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,300,200,3",
            "list": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,220,147,3,ffffff",
            "mapcircle": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,59,59,3,ffffff",
            "medium": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,600,450,1,ffffff",
            "noborder": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,600,450,3,ffffff",
            "orig": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg",
            "small": "https://d48-a.sdn.cz/d_48/c_img_H_D/4nhn51.jpeg?fl=res,112,84,1,ffffff"
        }
    ],
    "imported_data": null,
    "is_paid": true,
    "is_paid_or_noncom": true,
    "logos_url": [
        {
            "big": "https://d48-a.sdn.cz/d_48/c_img_H_D/jcgBX65.png?fl=res,140,140,3,ffffff",
            "description": {
                "id": 1446349,
                "metadata": {
                    "size": [
                        140,
                        140
                    ]
                },
                "source": "firmy_adminweb",
                "type": "logo"
            },
            "email": "https://d48-a.sdn.cz/d_48/c_img_H_D/jcgBX65.png",
            "form": "https://d48-a.sdn.cz/d_48/c_img_H_D/jcgBX65.png",
            "medium": "https://d48-a.sdn.cz/d_48/c_img_H_D/jcgBX65.png?fl=res,120,120,1,ffffff",
            "orig": "https://d48-a.sdn.cz/d_48/c_img_H_D/jcgBX65.png",
            "small": "https://d48-a.sdn.cz/d_48/c_img_H_D/jcgBX65.png?fl=res,70,70,1,ffffff"
        }
    ],
    "main_offer_type": "",
    "offers": [],
    "opening_time_additional_info": "Sobota pro firemní zákazníky po dohodě.",
    "opening_time_today": {
        "additional_info": "Sobota pro firemní zákazníky po dohodě.",
        "amEnd": {
            "hour": 16,
            "minute": 45
        },
        "amStart": {
            "hour": 7,
            "minute": 45
        },
        "date": "2022-10-21",
        "day": "friday",
        "exception_id": "",
        "nonstop": false,
        "relative_sort": 0,
        "specification_id": "open"
    },
    "phone": {
        "country_code": "420",
        "number": "596322020",
        "role": "Phone"
    },
    "region_district_name": "Karviná",
    "review_count": 9,
    "seo_name": "bosch-car-service-cru-servis-karvina-karvina-stare-mesto",
    "stars": 4,
    "subject_id": 3835170,
    "title": "CRU Servis",
    "title_addition": ", s.r.o.",
    "title_alternative": "BOSCH CAR SERVICE - CRU Servis Karviná",
    "title_alternative_web": "",
    "title_use_alternative": true,
    "title_web": "BOSCH CAR SERVICE - CRU Servis Karviná",
    "url": "http://www.cruservis.cz",
    "zbozi_premise_id": 0
}
```

## 💼  Support

⚡️ Feel free to [reach out](https://console.apify.com/actors/N3tfo0ZvLIcrOSSAA/issues) to the developer for any issues or suggestions for improvement.

![](https://images.apifyusercontent.com/o_-neKI6WLhgkP-7mZJvwUt9r0nRB4R6iF3cyty6t8Q/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMudXMtZWFzdC0xLmFtYXpvbmF3cy5jb20vNVN4Wmh3WXdwa25GazhlazktY2F0LmdpZg.webp)