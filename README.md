[Bayut List Search Scraper](https://apify.com/easyapi/bayut-list-search-scraper?fpr=data)

Efficiently scrape property listings from Bayut.com search results at scale. This actor extracts detailed information about properties listed on Bayut, including prices, locations, amenities, and agent details.

## Features

- 🏠 Scrape property listings from Bayut search results
- 📊 Extract comprehensive information for each listing
- 🔢 Customizable maximum number of results
- 📄 Automatic pagination handling
- 🚀 Built with Puppeteer for robust web scraping

## Input Parameters

| Field | Type | Description |
| --- | --- | --- |
| `searchUrl` | String | The Bayut search URL to scrape (e.g., '[https://www.bayut.com/for-sale/apartments/dubai/](https://www.bayut.com/for-sale/apartments/dubai/)') |
| `maxResults` | Integer | Maximum number of listings to scrape (default: 100) |

## Output

The actor provides detailed data for each property listing, including:

- Property ID and reference number
- Price and payment plan details
- Location and category information
- Property specifications (rooms, baths, area)
- Listing timestamps (created, updated, reactivated)
- Contact information and agency details
- Property status and verification information

## Use Cases

- Real estate market analysis
- Price comparison and trend tracking
- Investment opportunity identification
- Competitive analysis for real estate agencies
- Data aggregation for property portals

## Limitations

- Respect Bayut's terms of service and robots.txt
- Be mindful of rate limiting and implement appropriate delays between requests
- The actor may need updates if Bayut's website structure changes

## Resources

- [Apify SDK documentation](https://docs.apify.com/sdk/js/)
- [Bayut website](https://www.bayut.com/)

Get valuable insights into the UAE property market with the Bayut List Search Scraper!

### Input Example

A full explanation of an input example in JSON.

```
{
  "maxResults": 100,
  "searchUrl": "https://www.bayut.com/for-sale/apartments/dubai/business-bay/?price_min=200000&price_max=3000000"
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
	{
		"id": 6687232,
		"ownerID": 2346391,
		"userExternalID": "2346391",
		"sourceID": 1,
		"state": "active",
		"geography": {
			"lat": 25.183742835903,
			"lng": 55.263645360942
		},
		"purpose": "for-sale",
		"price": 3509999,
		"product": "superhot",
		"productLabel": "developer",
		"rentFrequency": null,
		"referenceNumber": "Binghatti-One -10390948",
		"permitNumber": "1669658275",
		"projectNumber": null,
		"title": "LUXURY PROJECT | LOCATED ON DXB CANAL | DEC 2026",
		"title_l1": "شقة في وان من بن غاطي،الخليج التجاري 2 غرف 3509999 درهم - 9758177",
		"title_l2": "位于商业湾，One by Binghatti 2 卧室的公寓 3509999 AED - 9758177",
		"title_l3": "Квартира в Бизнес Бей，One by Binghatti, 2 cпальни, 3509999 AED - 9758177",
		"externalID": "9758177",
		"slug": "luxury-project-located-on-dxb-canal-dec-2026-9758177",
		"slug_l1": "luxury-project-located-on-dxb-canal-dec-2026-9758177",
		"slug_l2": "luxury-project-located-on-dxb-canal-dec-2026-9758177",
		"slug_l3": "luxury-project-located-on-dxb-canal-dec-2026-9758177",
		"location": [
			{
				"id": 1,
				"level": 0,
				"externalID": "5001",
				"name": "UAE",
				"name_l1": "الإمارات",
				"name_l2": "阿联酋",
				"name_l3": "ОАЭ",
				"slug": "/uae",
				"slug_l1": "/uae",
				"slug_l2": "/uae",
				"slug_l3": "/uae"
			},
			{
				"id": 2,
				"level": 1,
				"externalID": "5002",
				"name": "Dubai",
				"name_l1": "دبي",
				"name_l2": "迪拜",
				"name_l3": "Дубай",
				"slug": "/dubai",
				"slug_l1": "/dubai",
				"slug_l2": "/dubai",
				"slug_l3": "/dubai"
			},
			{
				"id": 54,
				"level": 2,
				"externalID": "5093",
				"name": "Business Bay",
				"name_l1": "الخليج التجاري",
				"name_l2": "商业湾",
				"name_l3": "Бизнес Бей",
				"slug": "/dubai/business-bay",
				"slug_l1": "/dubai/business-bay",
				"slug_l2": "/dubai/business-bay",
				"slug_l3": "/dubai/business-bay",
				"type": "neighbourhood"
			},
			{
				"id": 87156,
				"level": 3,
				"externalID": "20255",
				"name": "One by Binghatti",
				"name_l1": "وان من بن غاطي",
				"name_l2": "One by Binghatti",
				"name_l3": "One by Binghatti",
				"slug": "/dubai/business-bay/one-by-binghatti",
				"slug_l1": "/dubai/business-bay/one-by-binghatti",
				"slug_l2": "/dubai/business-bay/one-by-binghatti",
				"slug_l3": "/dubai/business-bay/one-by-binghatti",
				"type": "condo-building"
			}
		],
		"category": [
			{
				"id": 1,
				"level": 0,
				"externalID": "1",
				"name": "Residential",
				"name_l1": "سكني",
				"name_l2": "居住物业",
				"name_l3": "Жилые",
				"slug": "residential",
				"slug_l1": "residential",
				"slug_l2": "residential",
				"slug_l3": "residential",
				"nameSingular": "Residential",
				"nameSingular_l1": "سكني",
				"nameSingular_l2": "居住物业",
				"nameSingular_l3": "Жилые"
			},
			{
				"id": 2,
				"level": 1,
				"externalID": "4",
				"name": "Apartments",
				"name_l1": "شقق",
				"name_l2": "公寓",
				"name_l3": "Апартаменты",
				"slug": "apartments",
				"slug_l1": "apartments",
				"slug_l2": "apartments",
				"slug_l3": "apartments",
				"nameSingular": "Apartment",
				"nameSingular_l1": "شقة",
				"nameSingular_l2": "公寓",
				"nameSingular_l3": "Квартира"
			}
		],
		"createdAt": 1726667493,
		"updatedAt": 1728429043,
		"reactivatedAt": 1726667493,
		"rooms": 2,
		"baths": 2,
		"area": 147.46035024,
		"coverPhoto": {
			"id": 739928849,
			"externalID": "185866573",
			"title": "One by Binghatti-3. jpg",
			"orderIndex": 0,
			"nimaScore": 5.999824674176876,
			"url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/739928849/30659cbfa33e4477be9e2c10946af57e",
			"main": true
		},
		"photoCount": 13,
		"videoCount": 0,
		"panoramaCount": 0,
		"phoneNumber": {
			"mobile": "+971505831526",
			"whatsapp": "971545695868",
			"proxyPhone": "+97142482208",
			"mobileNumbers": [
				"+971505831526"
			]
		},
		"contactName": "Binghatti Developer",
		"agency": {
			"id": 29811412,
			"objectID": 29811412,
			"name": "Binghatti Developers",
			"name_l1": "بن غاطي للتطوير العقاري م م ح",
			"name_l2": "Binghatti Developers",
			"name_l3": "Binghatti Developers",
			"externalID": "7796",
			"product": "premium",
			"productScore": 2,
			"licenses": [
				{
					"number": "1279",
					"authority": "DED"
				}
			],
			"logo": {
				"id": 727770318,
				"url": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/727770318/3da0fc5ba5da454584a6c454cafbad15"
			},
			"slug": "binghatti-developers-7796",
			"slug_l1": "binghatti-developers-7796",
			"slug_l2": "binghatti-developers-7796",
			"slug_l3": "binghatti-developers-7796",
			"tr": 1,
			"roles": [],
			"active": true,
			"createdAt": "2017-08-20T06:14:48+00:00",
			"commercialNumber": null,
			"shortNumber": null,
			"type": "agency",
			"performanceCohort": "not_determined"
		},
		"isVerified": true,
		"verification": {
			"updatedAt": 1726667500.547258,
			"eligible": true,
			"status": "verified",
			"verifiedAt": 1726667495,
			"trucheckedAt": 1726667495
		},
		"floorPlanID": null,
		"furnishingStatus": null,
		"extraFields": {
			"dldPropertySK": "9758177"
		},
		"type": "property",
		"deal": {
			"externalID": "30979",
			"startTime": 1728244800,
			"endTime": 1728849599
		},
		"ownerAgent": {
			"externalID": "2346391",
			"name": "Binghatti Developer",
			"name_l1": "Binghatti Developer",
			"name_l2": "Binghatti Developer",
			"name_l3": "Binghatti Developer",
			"user_image": "https://bayut-production.s3.eu-central-1.amazonaws.com/image/727887382/3392604bfea64a58a3f93cf96172604c",
			"user_image_id": 727887382,
			"isTruBroker": false,
			"slug": "binghatti-developer-2346391",
			"slug_l1": "binghatti-developer-2346391",
			"slug_l2": "binghatti-developer-2346391",
			"slug_l3": "binghatti-developer-2346391",
			"state": "active",
			"isProfileCompleted": true,
			"isComplete": true
		},
		"offplanDetails": {
			"saleType": "new",
			"originalPrice": null,
			"paidPrice": null,
			"dldWaiver": null
		},
		"completionStatus": "under-construction",
		"completionDetails": {
			"startDate": 1709236800,
			"completionDate": 1798660800,
			"completionPercentage": 11
		},
		"paymentPlanSummaries": [
			{
				"preHandoverPercentageSum": 70,
				"postHandoverPercentageSum": 30,
				"breakdown": {
					"downPaymentPercentage": 20,
					"preHandoverPercentage": 50,
					"handoverPercentage": 30,
					"postHandoverPercentage": null
				}
			}
		],
		"hasMatchingFloorPlans": false,
		"photoIDs": [
			739928849,
			739928850,
			739928851,
			739928852,
			739928853,
			739928854,
			739928855,
			739928856,
			739928857,
			739928858,
			739928859,
			739928860,
			739928861
		],
		"hidePrice": false,
		"locationPurposeTier": 1,
		"plotArea": null,
		"objectID": "6687232"
	},
    ...
]
```

## Related Actors

- 🏠 [Dubizzle List Search Scraper](https://apify.com/easyapi/dubizzle-list-search-scraper) - Extract property listings from Dubizzle.com with comprehensive data for UAE real estate market analysis.
- 🏠 [VRBO Property Listing Scraper](https://apify.com/easyapi/vrbo-property-listing-scraper) - Scrape vacation rental listings with detailed information including prices, ratings and amenities.
- 🏠 [Realtor.com Scraper](https://apify.com/easyapi/realtor-com-scraper) - Extract comprehensive real estate listings data from Realtor.com for market analysis.
- 🏠 [Rightmove Property Search Scraper](https://apify.com/easyapi/rightmove-property-search-scraper) - Scrape detailed property listings from UK's leading property website.
- 🏠 [Funda.nl Scraper](https://apify.com/easyapi/funda-nl-scraper) - Extract property listings data from Netherlands' leading real estate platform.
- 🏠 [Trulia Property Scraper](https://apify.com/easyapi/trulia-property-scraper) - Scrape real estate listings with comprehensive property details and agent information.
- 🏠 [99acres.com Scraper](https://apify.com/easyapi/99acres-com-scraper) - Extract property listings from India's leading real estate portal.
- 🏠 [Housing.com Scraper](https://apify.com/easyapi/housing-com-scraper) - Scrape detailed real estate listings with property configurations and amenities.
- 🏠 [Land.com Listing Scraper](https://apify.com/easyapi/land-com-listing-scraper) - Extract land and property listings with detailed property information and broker details.
- 🏨 [Hotels.com Scraper](https://apify.com/easyapi/hotels-com-scraper) - Scrape hotel listings with comprehensive details about prices and amenities.
- 🏨 [Booking Search Scraper](https://apify.com/easyapi/booking-search-scraper) - Extract detailed hotel information from Booking.com search results.
- 🏨 [TripAdvisor Hotels Scraper](https://apify.com/easyapi/tripadvisor-hotels-scraper) - Scrape hotel listings with detailed information and ratings.
- 👨‍💼 [PropertyFinder Agent Scraper](https://apify.com/easyapi/propertyfinder-agent-scraper) - Extract real estate agent profiles with contact details and listings count.
- 👥 [Realtor.com Agent Scraper](https://apify.com/easyapi/realtor-com-agent-scraper) - Scrape real estate agent profiles with comprehensive performance metrics.
- 🏨 [Hostelworld Scraper](https://apify.com/easyapi/hostelworld-scraper) - Extract detailed hostel information with prices and facilities.