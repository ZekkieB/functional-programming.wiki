# The concept

## Mindmap

![](https://i.gyazo.com/cdef295b0dd3d4751ad79e0152deb9b6.png)

## Research Question

"How many parking meters got added trough a year within a certain city"
Assumption:

_I expect to find a gain in cities that have high work traffic, like Amsterdam, Utrecht and the Hague. Because the Netherlands is trying to discourage people to travel by care and encourage traveling by public transport. One of the reasons is to minimize the pollution above bigger cities._


### Sub questions

- "Does the amount of new car registrations contribute to the increase/decrease of parking meters?"
Assumption:

_I assume that car use has been increased, so the parking places should naturally increase too. And for that reason, parking meters increases too._

- "Do mobile payments  contribute to increase/decrease of parking meters?"

_Because people are paying for parking spots with the mobile phone, there might be a decrease in parking meters_

- "Do the amount of parking meters in a parking zone have an effect on the parking prices?"

_I assume parking zones with multiple parking meters are more expensive than smaller ones. Because a bigger parking zone should mean it is usually very crowded. And for that reason it's more expensive than smaller parking zones._  

## Datasets

To realize my concept I want to use the following datasets.

### Open Data Parkeren: GEO VERKOOPPUNT

[url](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEO-VERKOOPPUNT/cgqw-pfbp)
```
The data is a list of parking meters, the start date of the parking meters and where they are located.
```

```json
{
	"areamanagerid": "299",
	"location":{
		"latitude": "51.930899297",
		"longitude": "6.076162452"
	},
	"sellingpointdesc": "Parkeerterrein Haspelstraat",
	"sellingpointid": "8704",
	"startdatesellingpoint": "20180604"
}
```

#### Desired format/transformation
I want to transform the data into something like this.
```json
{
       "date": "Wed Nov 04 2020 13:48:00 GMT+0100 (Central European Standard Time)",
       "amount: 100"
}
```
The reason why I want to do this, is so I could create a visualization per year and each month of that year.

### Open Data RDW: Gekentekende_voertuigen
[url](https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen/m9d7-ebf2)
```
This dataset contains a list of car registrations and their specifications
```

```json
{
	"kenteken":"92ZGSX",
	"voertuigsoort":"Personenauto",
	"merk":"DACIA","handelsbenaming":
	"LOGAN","vervaldatum_apk":"20190617",
	"datum_tenaamstelling":"20181121",
	"bruto_bpm":"4899",
	"inrichting":"MPV",
	"aantal_zitplaatsen":"7",
	"eerste_kleur":"BLAUW",
	"tweede_kleur":"Niet geregistreerd",
	"aantal_cilinders":"4",
	"cilinderinhoud":"1461",
	"massa_ledig_voertuig":"1220",
	"toegestane_maximum_massa_voertuig":"1860",
	"massa_rijklaar":"1320",
	"maximum_massa_trekken_ongeremd":"660",
	"maximum_trekken_massa_geremd":"1300",
	"zuinigheidslabel":"C",
	"datum_eerste_toelating":"20080331",
	"datum_eerste_afgifte_nederland":"20080331",
	"wacht_op_keuren":"Geen verstrekking in Open Data",
	"wam_verzekerd":"Ja",
	"aantal_deuren":"4",
	"aantal_wielen":"4",
	"afstand_hart_koppeling_tot_achterzijde_voertuig":"0",
	"afstand_voorzijde_voertuig_tot_hart_koppeling":"0",
	"lengte":"445",
	"breedte":"0",
	"europese_voertuigcategorie":"M1",
	"plaats_chassisnummer":"op r. schroefveerkoker onder motorkap",
	"technische_max_massa_voertuig":"1860",
	"typegoedkeuringsnummer":"e2*2001/116*0314*13",
	"variant":"KSD0K",
	"uitvoering":"KSD0KJ",
	"volgnummer_wijziging_eu_typegoedkeuring":"0",
	"vermogen_massarijklaar":"0.04",
	"wielbasis":"290","export_indicator":"Ja",
	"openstaande_terugroepactie_indicator":"Nee",
	"taxi_indicator":"Ja",
	"maximum_massa_samenstelling":"2700",
	"aantal_rolstoelplaatsen":"0",
	"api_gekentekende_voertuigen_assen":"https://opendata.rdw.nl/resource/3huj-srit.json",
	"api_gekentekende_voertuigen_brandstof":"https://opendata.rdw.nl/resource/8ys7-d773.json",
	"api_gekentekende_voertuigen_carrosserie":"https://opendata.rdw.nl/resource/vezc-m2t6.json",
	"api_gekentekende_voertuigen_carrosserie_specifiek":"https://opendata.rdw.nl/resource/jhie-znh9.json",
	"api_gekentekende_voertuigen_voertuigklasse":"https://opendata.rdw.nl/resource/kmfi-hrps.json"
}
```
#### Desired format/transformation
I want to transform and format the data like this. Pretty much like that dataset above
```json
{
       "registrationDate": "Wed Nov 04 2020 13:48:00 GMT+0100 (Central European Standard Time)",
       "amount: 100"
}
```