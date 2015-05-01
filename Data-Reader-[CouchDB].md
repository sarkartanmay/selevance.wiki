Reading TestData [ Couch DB] –

We need to create a couch DB database for test data purpose. And under this database create one or more than one document for test data.
Say for example the “Database” named as “testdb1” and under it, there is three set of “Document” having same Field name

Database: testdb1

![Database](http://lh3.googleusercontent.com/-8BfpZY06duk/VUO8bsWTUVI/AAAAAAAABY8/ZqBxYAvHUTM/w702-h163-no/image1.png)

Document: 3 set of document

![Document](http://lh5.googleusercontent.com/-b9oFdleK1KA/VUO8buUSljI/AAAAAAAABZA/UrAxvdxDM_Y/w702-h257-no/image2.png)

JSON format: 

`{"total_rows":3,"offset":0,"rows":[
{"id":"dataSet1","key":"dataSet1","value":{"rev":"2-8e9debe3f314e3021270deb6bc914e38"}},
{"id":"dataSet2","key":"dataSet2","value":{"rev":"3-5dccbb15e9645d7e2f19954b24567237"}},
{"id":"dataSet3","key":"dataSet3","value":{"rev":"2-52754198ecdadf23fea9915a1d072d74"}}
]}`

Test Data: Multiple fields of test data

![TestData](http://lh6.googleusercontent.com/-uFbqB0nW664/VUO8boCzAOI/AAAAAAAABY4/M_17Gnqagik/w702-h272-no/image3.png)

JSON Format:

`{"_id":"dataSet1","_rev":"2-8e9debe3f314e3021270deb6bc914e38","Fname":"Sukumar","Lname":"Roy","Address":"Home"}`


Now open “config.property” file and provide the couchdb url information on it.
Host=http://127.0.0.1:5984
Now before our test method we need to provide the following annotation <br/>
`@Test(description = "Sample Test case with CouchDB Test data", dataProviderClass= TestData.class, dataProvider = "COUCH" )`<br/>
`@SelevanceDB(source = "testdb1")`


And after 3set of execution the result will looks like this -

![Result](http://lh5.googleusercontent.com/-STX07Y24frQ/VUO8cXyZEaI/AAAAAAAABZE/DnPzy4yjb2g/w701-h182-no/image4.png)