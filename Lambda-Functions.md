

### Deployment

[Update AWS Guide Here](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-package.html)
1. Clone repo and CD to selected lambda function folder i.e `putLocationData`
2. zip -r function.zip ./
3. On AWS create a empty lambda function and remove the index.js file
4. run `aws lambda update-function-code --function-name my-function --zip-file fileb://function.zip`
   - where `my-function` is the name of the lambda function you just created.
5. Reload your AWS page and you should see the files 


### End Points

#### GET getLocationData
``` json
{
  "path": "/",
  "httpMethod": "GET",
  "headers": {
    "Accept": "/",
    "Authorization": "eyJraWQiOiJLTzRVMWZs",
    "content-type": "application/json; charset=UTF-8"
  },
  "queryStringParameters": {
    "parkURL": "/benton/fitton-green"
  },
  "pathParameters": null,
  "requestContext": {
    "authorizer": {
      "claims": {
        "cognito:username": "the_username"
      }
    }
  },
  "body": "{\"Location\":\"Fitton Green 1\"}"
}
```

