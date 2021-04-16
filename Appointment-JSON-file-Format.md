A full example of the JSON file format used for storing appointment data can be found in `vaxfinder/examples/appointment_example.json`:

```json
  {
    "name": "vaxshack",
    "vaccines": ["AZ"],
    "month": 4,
    "day": 13,
    "requirements": {
      "minimumAge": 0,
      "maximumAge": 100,
      "postalCodes": ["S61 2ZA"],
      "tags": ["cancer", "racialized"],
      "requiredTags": ["hotspot"]
    },
    "location": {
      "line1": "33 Celestial Road",
      "postal": "S61 2ZA",
      "city": "Nanoose",
      "province": "BC",
      "line2": "Apt. 55A"
    }
   }
```


Most of these fields should be self-explanatory. In `requirements`, `postalCodes` corresponds to the postal codes in which the appointment is applicable to. An empty list means all codes. `tags` are a list of special eligibility conditions; requiredTags are conditions that *must* be fulfilled to receive an appointment.

Optional fields are `tags` and `line2` - you can supply an empty list and string for them, respectively. 
These 2 letter codes correspond to each vaccine:
* PF: Pfizer
* MD: Moderna
* AZ: AstraZeneca
* JJ: Johnson and Johnson
* NV: Novavax