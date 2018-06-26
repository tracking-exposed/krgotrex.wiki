The system query periodically OpenStreetMap, and fetch website from an area.
the center of this area is the Berlin Google Campus.

The website [kreuzberg.google.tracking.exposed](https://kreuzberg.google.tracking.exposed) is the representation of this [git repository](https://github.com/tracking-exposed/krgotrex).

From OpenStreetMap the websites are retrieved, and then analyzed with the [invi.sible.link framework](https://invi.sible.link/final-report), it computes an analysis of third-party trackers. We use this results to do a campaign explaining third-party tracking.

# API

### Analyzed site list 
`GET https://kreuzberg.google.tracking.exposed/api/v1/sites/krgotrex`

Returns one object for every site analyzed, i.e:
```
"campaign": "krgotrex", 
"frequency": 5, 
"href": "http://www.stadtentwicklung.berlin.de/verkehr/lenkung/vlb/de/radzaehlungen.shtml", 
"id": "27ed12833b67ef6195a8e0445191d2dffedc75be", 
"iteration": 1, 
"kind": "Kontaktschleife der Fahrradzählstelle", 
"lastCheckTime": "2018-06-24T08:20:42.131Z", 
"lastResultId": "a851875f5471eac53b9548f0c89910fe9e84a077", 
"latitude": "52.4929864", 
"longitude": "13.4296831", 
"name": "Zählstelle Maybachufer Richtung Osten / Westen"
```

### All the Google evidences
`GET https://kreuzberg.google.tracking.exposed/api/v1/google/krgotrex`

Returns one object for every Google evidence per site tested, and one object marked as `target: true` for every site tested (it is helpful to spot a site with 0 evidences)
```
    {
        "href": "http://www.goldberg-bar.de/", 
        "requestTime": "2018-06-24T08:30:44.365Z", 
        "target": true, 
        "url": "http://www.goldberg-bar.de/"
    }, 
    {
        "company": "Google", 
        "href": "http://www.goldberg-bar.de/", 
        "product": "Google Tag Manager", 
        "requestTime": "2018-06-24T08:30:44.422Z", 
        "url": "https://www.googletagmanager.com/gtm.js?id=GTM-5HJ84P"
    }, 
```

### All the trackers evidences
`GET https://kreuzberg.google.tracking.exposed/api/v1/results/krgotrex`

It return one object per site tested. It report all the **companies** detected, all the **unrecognized** third-parties, and all the **cookies**
```
    {
        "_id": "5b318b301591b35851847c2a", 
        "campaign": "krgotrex", 
        "companies": [
            "Lockerz"
        ], 
        "cookies": [
            "addtoany.com", 
            "addtoany.com", 
            "addtoany.com"
        ], 
        "href": "http://sdw-neukoelln.de", 
        "id": "dd6b0f58b91f46a9bc0ef87b0853b0e72560f671", 
        "javascripts": 2, 
        "requestTime": "2018-06-24T08:30:44.603Z", 
        "unrecognized": []
    }, 
```
