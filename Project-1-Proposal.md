Project 1 Proposal:

Our application will use the dominant colors for a specific user photo that is returned from the Google vision API. We will then use that data to populate a set of images with these dominant colors in order to display a repeated theme in the images available in the user's profile.

In addition, if time allows, we will allow the user to add a tag to refine the results displayed. For example, they can add the tag "flowers" and photos relevant to that tag will be displayed.

The User Interface for application will be similar to the following mock up.

![Mock-up](https://raw.githubusercontent.com/akailany/Project-1-Web-Systems/main/Mock-up.png)


API calls and Data Store values:
## Facebook API call:

{
  "id": "407677310629056",
  "name": "Alasply Attia"
  “photos”: {
	“data”: [
		{
		  “created_time”: “09,08,2019,13:21:06”
		  “name”: “New York”
		  “id”: “1947162983028”
		}
}


## Return JSON array:
{
“link”:” https://www.facebook.com/photo.php?fbid=1947162983028&set=pb.100041603705764.-2207520000..&type=3”
“id”: “1947162983028”
}


## Request Google API

{
  "requests": [
    {
      "features": [

{
          "maxResults": 50,
          "type": "IMAGE_PROPERTIES"
        },
]

## Return API response

"dominantColors": {
      "colors": [
        {
          "color": {
            "blue": 90,
            "green": 177,
            "red": 237
          },
          "hex": "EDB15A",
          "percent": 27.543246873175065,
          "percentRounded": 28,
          "pixelFraction": 0.024436686,
          "rgb": "237, 177,\n 90",
          "score": 0.18218341
        },
        {
          "color": {
            "blue": 165,
            "green": 195,
            "red": 212
          },
          "hex": "D4C3A5",
          "percent": 12.16852625962376,
          "percentRounded": 12,
          "pixelFraction": 0.027504496,
          "rgb": "212, 195,\n 165",
          "score": 0.0804881
        },
        {
          "color": {
            "blue": 83,
            "green": 114,
            "red": 131
          },
          "hex": "837253",
          "percent": 8.523418570915647,
          "percentRounded": 9,
          "pixelFraction": 0.054268487,
          "rgb": "131, 114,\n 83",
          "score": 0.05637772
        },
        {
          "color": {
            "blue": 37,
            "green": 78,
            "red": 118
          },
          "hex": "764E25",
          "percent": 1.7490798515909707,
          "percentRounded": 2,
          "pixelFraction": 0.002221517,
          "rgb": "118, 78,\n 37",
          "score": 0.0115692
        },
        {
          "color": {
            "blue": 21,
            "green": 23,
            "red": 29
          },
          "hex": "1D1715",
          "percent": 1.690007813651244,
          "percentRounded": 2,
          "pixelFraction": 0.0029620226,
          "rgb": "29, 23,\n 21",
          "score": 0.011178471
        },
        {
          "color": {
            "blue": 96,
            "green": 182,
            "red": 221
          },
          "hex": "DDB660",
          "percent": 16.009594328586054,
          "percentRounded": 16,
          "pixelFraction": 0.023484608,
          "rgb": "221, 182,\n 96",
          "score": 0.10589465
        },
        {
          "color": {
            "blue": 121,
            "green": 185,
            "red": 214
          },
          "hex": "D6B979",
          "percent": 8.713267028896873,
          "percentRounded": 9,
          "pixelFraction": 0.0140696075,
          "rgb": "214, 185,\n 121",
          "score": 0.057633463
        },
        {
          "color": {
            "blue": 120,
            "green": 190,
            "red": 171
          },
          "hex": "ABBE78",
          "percent": 7.95841310628838,
          "percentRounded": 8,
          "pixelFraction": 0.1483127,
          "rgb": "171, 190,\n 120",
          "score": 0.05264052
        },
        {
          "color": {
            "blue": 201,
            "green": 226,
            "red": 240
          },
          "hex": "F0E2C9",
          "percent": 7.880360198694092,
          "percentRounded": 8,
          "pixelFraction": 0.020099439,
          "rgb": "240, 226,\n 201",
          "score": 0.052124243
        },
        {
          "color": {
            "blue": 94,
            "green": 166,
            "red": 154
          },
          "hex": "9AA65E",
          "percent": 7.7640859685779136,
          "percentRounded": 8,
          "pixelFraction": 0.22119962,
          "rgb": "154, 166,\n 94",
          "score": 0.051355153
        }
      ]
    }
  },


## Entities saved in Data Store

{
"user_id": "407677310629056",

  "picture_id": "1947162983028",
	{
      "dominant_hex_1": "EDB15A"
		{“percent”: “27.543246873175065”}
      "dominant_hex_2": "9AA65E"
		{“percent”: “12.16852625962376”}
      "dominant_hex_3": "F0E2C9"
		{“percent”: “7.7640859685779136”}
      }

}
