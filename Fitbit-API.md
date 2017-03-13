In order to able to consume Fitbit's public API we have to follow the following steps (the complete documentation is at https://dev.fitbit.com/docs/oauth2):

1. Your application redirects the user to Fitbit's authorization page. 
2. Upon user consent, Fitbit redirects the user back to your application's redirect URL with an authorization code as a URL parameter.
3. Your application exchanges the authorization code for an access token and refresh token. 
4. Your application stores the access token and refresh token. It will use the access token to make requests to the Fitbit API. It will use the refresh token to obtain a new access token when the access token expires without having to re-prompt the user. 

## Authorization Process

The Authorization Code url looks something like this (url has been changed so it's easier to read):

```
https://www.fitbit.com/oauth2/authorize?response_type=code
	&client_id=22942C
	&redirect_uri=http://example.com/fitbit_auth
	&scope=activity+nutrition+heartrate+location+nutrition+profile+settings+sleep+social+weight
```

This is a sample real (at the time of writing) request to get the Authentication Code:

```
https://www.fitbit.com/oauth2/authorize?response_type=code&client_id=228CJ8&redirect_uri=https%3A%2F%2Ffitbitfunctionsapp.azurewebsites.net%2Fapi%2FHttpTriggerCSharp1%3Fcode%3DLuvqkWc8OKsA3igutQP3GCha1oRN2Y5ASqgG1PaXwtXYHhyQvLZ6Cg%3D%3D&scope=activity%20nutrition%20heartrate%20location%20nutrition%20profile%20settings%20sleep%20social%20weight
```
You can use that in a browser and will get something like the following:

![image](https://cloud.githubusercontent.com/assets/904058/23828077/5ceb63fe-067a-11e7-9c0a-7647e9666d00.png)

After clicking `Allow` on that page Fitbit will call (will perform a GET request) your `redirect_uri` as shown below:

```
https://fitbitfunctionsapp.azurewebsites.net/api/HttpTriggerCSharp1?code=LuvqkWc8OKsA3igutQP3GCha1oRN2Y5ASqgG1PaXwtXYHhyQvLZ6Cg==&code=abba52f7d871ee038cdbc9ec0a4112690c3c9999#_=_
```

![image](https://cloud.githubusercontent.com/assets/904058/23828219/02a5b326-0680-11e7-9d9a-c11e60c00fcd.png)


## Access Token Request

```
POST https://api.fitbit.com/oauth2/token 
Authorization: Basic MjI4Q0o4OjVjNGM5ZTU5OWI4MzdhMzgwNDA3OTNjNTNmMTY3MzEx
Content-Type: application/x-www-form-urlencoded

client_id=228CJ8&grant_type=authorization_code&redirect_uri=https%3A%2F%2Ffitbitfunctionsapp.azurewebsites.net%2Fapi%2FHttpTriggerCSharp1%3Fcode%3DLuvqkWc8OKsA3igutQP3GCha1oRN2Y5ASqgG1PaXwtXYHhyQvLZ6Cg%3D%3D&code=abba52f7d871ee038cdbc9ec0a4112690c3c9999
```

#### Response:

```
HTTP/1.1 200 OK
Date: Sun, 12 Mar 2017 01:25:40 GMT
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Cache-control: no-cache, private
Content-Language: en-US
Vary: Accept-Encoding
X-Frame-Options: SAMEORIGIN
Server: cloudflare-nginx
CF-RAY: 33e2f5fdbb006e5c-SJC

208
{"access_token":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyODdOTlciLCJhdWQiOiIyMjhDSjgiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJyc29jIHJzZXQgcmFjdCBybG9jIHJ3ZWkgcmhyIHJwcm8gcm51dCByc2xlIiwiZXhwIjoxNDg5MzEwNzQwLCJpYXQiOjE0ODkyODE5NDB9.jIwqe3oQkzkVEAZPiqPP0r6n9bR3x1k_x7Bs2NGfpQs","expires_in":28800,"refresh_token":"226abf2f1ceeb55855350d19ac2c68e48e4241980849125ff9876e86bf32b667","scope":"profile social location settings weight sleep activity heartrate nutrition","token_type":"Bearer","user_id":"287NNW"}
0
```

More readable:

```json
{
	"access_token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyODdOTlciLCJhdWQiOiIyMjhDSjgiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJyc29jIHJzZXQgcmFjdCBybG9jIHJ3ZWkgcmhyIHJwcm8gcm51dCByc2xlIiwiZXhwIjoxNDg5MzEwNzQwLCJpYXQiOjE0ODkyODE5NDB9.jIwqe3oQkzkVEAZPiqPP0r6n9bR3x1k_x7Bs2NGfpQs",
	"expires_in": 28800,
	"refresh_token": "226abf2f1ceeb55855350d19ac2c68e48e4241980849125ff9876e86bf32b667",
	"scope": "profile social location settings weight sleep activity heartrate nutrition",
	"token_type": "Bearer",
	"user_id": "287NNW"
}
```

## Get Foods Logs

Retrieves logged foods in a certain date

```
GET https://api.fitbit.com/1/user/-/foods/log/date/2017-03-11.json HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyODdOTlciLCJhdWQiOiIyMjhDSjgiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJyc29jIHJzZXQgcmFjdCBybG9jIHJ3ZWkgcmhyIHJwcm8gcm51dCByc2xlIiwiZXhwIjoxNDg5MzEwNzQwLCJpYXQiOjE0ODkyODE5NDB9.jIwqe3oQkzkVEAZPiqPP0r6n9bR3x1k_x7Bs2NGfpQs
Host: api.fitbit.com
```

#### Response

```
HTTP/1.1 200 OK
Date: Sun, 12 Mar 2017 01:40:06 GMT
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Cache-control: no-cache, private
Content-Language: en
Vary: Accept-Encoding
Fitbit-Rate-Limit-Limit: 150
Fitbit-Rate-Limit-Remaining: 150
Fitbit-Rate-Limit-Reset: 1194
X-Frame-Options: SAMEORIGIN
Server: cloudflare-nginx
CF-RAY: 33e30b25bd8e6bc8-SJC

125b
{"foods":[{"isFavorite":false,"logDate":"2017-03-11","logId":10288545257,"loggedFood":{"accessLevel":"PUBLIC","amount":10,"brand":"Don Francisco's","calories":25,"foodId":692050159,"locale":"en_US","mealTypeId":1,"name":"Queso Fresco, with Sea Salt","unit":{"id":147,"name":"gram","plural":"grams"},"units":[226,180,147,389]}},{"isFavorite":false,"logDate":"2017-03-11","logId":10288931565,"loggedFood":{"accessLevel":"PUBLIC","amount":1.5,"brand":"Mi Rancho","calories":105,"foodId":692180627,"locale":"en_US","mealTypeId":1,"name":"Organic Corn Tortillas","unit":{"id":359,"name":"tortilla","plural":"tortillas"},"units":[359,226,180,147,389]}},{"isFavorite":false,"logDate":"2017-03-11","logId":10290068429,"loggedFood":{"accessLevel":"PUBLIC","amount":0.5,"brand":"","calories":130,"foodId":82227,"locale":"en_US","mealTypeId":1,"name":"Beans","unit":{"id":91,"name":"cup","plural":"cups"},"units":[304,91,256,279,226,180,147,389]},"nutritionalValues":{"calories":130,"carbs":28.74,"fat":4.11,"fiber":13.68,"protein":8.83,"sodium":379.6}},{"isFavorite":false,"logDate":"2017-03-11","logId":10290091174,"loggedFood":{"accessLevel":"PUBLIC","amount":75,"brand":"","calories":33,"foodId":81401,"locale":"en_US","mealTypeId":1,"name":"Pineapple","unit":{"id":147,"name":"gram","plural":"grams"},"units":[311,91,256,279,226,180,147,389]},"nutritionalValues":{"calories":33,"carbs":8.51,"fat":0,"fiber":0.49,"protein":0.49,"sodium":2.67}},{"isFavorite":false,"logDate":"2017-03-11","logId":10290097937,"loggedFood":{"accessLevel":"PUBLIC","amount":1,"brand":"","calories":80,"foodId":81409,"locale":"en_US","mealTypeId":2,"name":"Apple","unit":{"id":204,"name":"medium","plural":"mediums"},"units":[204,179,226,180,147,389]},"nutritionalValues":{"calories":80,"carbs":22,"fat":0,"fiber":5,"protein":0,"sodium":0}},{"isFavorite":false,"logDate":"2017-03-11","logId":10290113296,"loggedFood":{"accessLevel":"PUBLIC","amount":89,"brand":"","calories":80,"foodId":81000,"locale":"en_US","mealTypeId":2,"name":"Banana","unit":{"id":147,"name":"gram","plural":"grams"},"units":[16,121,120,304,319,204,179,91,256,279,226,180,147,389]},"nutritionalValues":{"calories":80,"carbs":19.15,"fat":0.28,"fiber":1.96,"protein":1.02,"sodium":1.34}},{"isFavorite":false,"logDate":"2017-03-11","logId":10290662075,"loggedFood":{"accessLevel":"PRIVATE","amount":2,"brand":"Amazing Grass","calories":220,"creatorEncodedId":"287NNW","foodId":714679952,"mealTypeId":2,"name":"Protein Superfood","unit":{"id":301,"name":"scoop","plural":"scoops"},"units":[301]},"nutritionalValues":{"calories":220,"carbs":8,"fat":5,"fiber":6,"protein":40,"sodium":500}},{"isFavorite":false,"logDate":"2017-03-11","logId":10291280085,"loggedFood":{"accessLevel":"PUBLIC","amount":0.5,"brand":"","calories":50,"foodId":83070,"locale":"en_US","mealTypeId":2,"name":"Natural Peanut Butter","unit":{"id":349,"name":"tbsp","plural":"tbsp"},"units":[349,364]},"nutritionalValues":{"calories":50,"carbs":1.63,"fat":4,"fiber":0.5,"protein":2.13,"sodium":11.25}},{"isFavorite":false,"logDate":"2017-03-11","logId":10291341943,"loggedFood":{"accessLevel":"PUBLIC","amount":1,"brand":"Califia Farms","calories":70,"foodId":22792195,"locale":"en_US","mealTypeId":2,"name":"Almondmilk","unit":{"id":91,"name":"cup","plural":"cups"},"units":[209,189,128,364,349,91,256,279,401]}},{"isFavorite":false,"logDate":"2017-03-11","logId":10289737371,"loggedFood":{"accessLevel":"PRIVATE","amount":39,"brand":"","calories":43,"creatorEncodedId":"287NNW","foodId":715983788,"mealTypeId":3,"name":"Chicken Breast, Boneless Skinless, Cooked","unit":{"id":147,"name":"gram","plural":"grams"},"units":[226,180,147,389]},"nutritionalValues":{"calories":43,"carbs":0,"fat":0.48,"fiber":0,"protein":8.94,"sodium":24.76}},{"isFavorite":false,"logDate":"2017-03-11","logId":10289210799,"loggedFood":{"accessLevel":"PRIVATE","amount":13,"brand":"Rustic Bakery","calories":64,"creatorEncodedId":"287NNW","foodId":716468289,"mealTypeId":7,"name":"Pecan Shortbread","unit":{"id":147,"name":"gram","plural":"grams"},"units":[226,180,147,389]},"nutritionalValues":{"calories":64,"carbs":6.42,"fat":4.13,"fiber":0.46,"protein":0.92,"sodium":0}},{"isFavorite":false,"logDate":"2017-03-11","logId":10292065078,"loggedFood":{"accessLevel":"PRIVATE","amount":20,"brand":"Dulmich","calories":45,"creatorEncodedId":"287NNW","foodId":715968533,"mealTypeId":7,"name":"Picachitos","unit":{"id":147,"name":"gram","plural":"grams"},"units":[226,180,147,389]},"nutritionalValues":{"calories":45,"carbs":11,"fat":0,"fiber":0.36,"protein":0,"sodium":13}}],"goals":{"calories":1700},"summary":{"calories":945,"carbs":134.94,"fat":25.28,"fiber":30.95,"protein":68.1,"sodium":1145.48,"water":1140}}
0
```

## Refresh Access Token

When the token expires we get the following 401 Unauthorized error as a response:

```
HTTP/1.1 401 Unauthorized
Date: Sun, 12 Mar 2017 17:43:16 GMT
Content-Type: application/json;charset=utf-8
Content-Length: 474
Connection: keep-alive
WWW-Authenticate: Bearer realm="api.fitbit.com"
X-Frame-Options: SAMEORIGIN
Server: cloudflare-nginx
CF-RAY: 33e88e06a9446db4-SJC

{
	"errors": [{
			"errorType": "expired_token",
			"message": "Access token expired: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyODdOTlciLCJhdWQiOiIyMjhDSjgiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJyc29jIHJzZXQgcmFjdCBybG9jIHJ3ZWkgcmhyIHJwcm8gcm51dCByc2xlIiwiZXhwIjoxNDg5MzEwNzQwLCJpYXQiOjE0ODkyODE5NDB9.jIwqe3oQkzkVEAZPiqPP0r6n9bR3x1k_x7Bs2NGfpQs. Visit https://dev.fitbit.com/docs/oauth2 for more information on the Fitbit Web API authorization process."
		}
	],
	"success": false
}
```

#### Request:

```
POST https://api.fitbit.com/oauth2/token HTTP/1.1
Authorization: Basic MjI4Q0o4OjVjNGM5ZTU5OWI4MzdhMzgwNDA3OTNjNTNmMTY3MzE9
Accept: application/json, application/xml, text/json, text/x-json, text/javascript, text/xml
User-Agent: RestSharp/105.2.3.0
Content-Type: application/x-www-form-urlencoded
Host: api.fitbit.com
Content-Length: 103
Accept-Encoding: gzip, deflate
Connection: Keep-Alive

grant_type=refresh_token&refresh_token=226abf2f1ceeb55855350d19ac2c68e48e4241980849125ff9876e86bf32b667
```

#### Response

```
HTTP/1.1 200 OK
Date: Sun, 12 Mar 2017 18:22:43 GMT
Content-Type: application/json;charset=UTF-8
Connection: keep-alive
Cache-control: no-cache, private
Content-Language: en-US
Vary: Accept-Encoding
X-Frame-Options: SAMEORIGIN
Server: cloudflare-nginx
CF-RAY: 33e8c7d07f43288e-SJC
Content-Length: 520

{"access_token":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyODdOTlciLCJhdWQiOiIyMjhDSjgiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJyc29jIHJzZXQgcmFjdCBybG9jIHJ3ZWkgcmhyIHJwcm8gcm51dCByc2xlIiwiZXhwIjoxNDg5MzcxNzYzLCJpYXQiOjE0ODkzNDI5NjN9.wYbDeL8OLX-l9nUktzKqxQumkLM_f7wofkV7Ng1HxfY","expires_in":28800,"refresh_token":"41f84ccd9c3c9aa3fe336dbc6db49fb38c372260f4ef8599b241eaed756186c1","scope":"weight sleep social location heartrate profile settings nutrition activity","token_type":"Bearer","user_id":"287NNW"}
```

I.e.: 

```json
{
	"access_token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyODdOTlciLCJhdWQiOiIyMjhDSjgiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJyc29jIHJzZXQgcmFjdCBybG9jIHJ3ZWkgcmhyIHJwcm8gcm51dCByc2xlIiwiZXhwIjoxNDg5MzcxNzYzLCJpYXQiOjE0ODkzNDI5NjN9.wYbDeL8OLX-l9nUktzKqxQumkLM_f7wofkV7Ng1HxfY",
	"expires_in": 28800,
	"refresh_token": "41f84ccd9c3c9aa3fe336dbc6db49fb38c372260f4ef8599b241eaed756186c1",
	"scope": "weight sleep social location heartrate profile settings nutrition activity",
	"token_type": "Bearer",
	"user_id": "287NNW"
}
```