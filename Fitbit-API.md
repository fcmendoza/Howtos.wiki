The Authentication Code url looks something like this (the url has been changed so it's easier to read):

```
https://www.fitbit.com/oauth2/authorize?response_type=code
	&client_id=22942C
	&redirect_uri=http://example.com/fitbit_auth
	&scope=activity+nutrition+heartrate+location+nutrition+profile+settings+sleep+social+weight
```

Sample real (at the time of writing) request to get the Authentication Code:

```
https://www.fitbit.com/oauth2/authorize?response_type=code&client_id=228CJ8&redirect_uri=https%3A%2F%2Ffitbitfunctionsapp.azurewebsites.net%2Fapi%2FHttpTriggerCSharp1%3Fcode%3DLuvqkWc8OKsA3igutQP3GCha1oRN2Y5ASqgG1PaXwtXYHhyQvLZ6Cg%3D%3D&scope=activity%20nutrition%20heartrate%20location%20nutrition%20profile%20settings%20sleep%20social%20weight
```
You can use that in a browser and will get something like the following:

![image](https://cloud.githubusercontent.com/assets/904058/23828077/5ceb63fe-067a-11e7-9c0a-7647e9666d00.png)

After clicking `Allow` on that page Fitbit will call (will perform a GET request) your `redirect_uri` as shown below:

```
https://fitbitfunctionsapp.azurewebsites.net/api/HttpTriggerCSharp1?code=LuvqkWc8OKsA3igutQP3GCha1oRN2Y5ASqgG1PaXwtXYHhyQvLZ6Cg==&code=abba52f7d871ee038cdbc9ec0a4112690c3c9999#_=_
```

![image](https://cloud.githubusercontent.com/assets/904058/23828136/e83bcb72-067c-11e7-9805-d2538b5ea2f6.png)


### Access Token Request

```
POST https://api.fitbit.com/oauth2/token 
Authorization: Basic MjI4Q0o4OjVjNGM5ZTU5OWI4MzdhMzgwNDA3OTNjNTNmMTY3MzEx
Content-Type: application/x-www-form-urlencoded

client_id=228CJ8&grant_type=authorization_code&redirect_uri=https%3A%2F%2Ffitbitfunctionsapp.azurewebsites.net%2Fapi%2FHttpTriggerCSharp1%3Fcode%3DLuvqkWc8OKsA3igutQP3GCha1oRN2Y5ASqgG1PaXwtXYHhyQvLZ6Cg%3D%3D&code=abba52f7d871ee038cdbc9ec0a4112690c3c9999
```