Reading TestData [Mongo DB] –

We need to create a Mongo DB database for test data purpose. And under this database create one Collection and under it create all the Document for test data.
Say for example the Database named as “tandb” and under it, there is collection named “testcollection” which have our test data document having all same Field names.<br/>

![MongoDB](http://lh6.googleusercontent.com/-yljTHzuJCCw/VUYj5GONXOI/AAAAAAAABd4/hju0A1spaIw/w702-h294-no/image1.png)

Now open “config.property” file and provide the couchdb url information on it.<br/>
`#----------------- Mongo DB ----------------`<br/>
`Host=localhost:27017`<br/>
`DataBase=tandb`<br/>

Now before our test method we need to provide the following annotation<br/>
`@Test(description = "Sample Test case with Mongo DB Test data", dataProviderClass=TestData.class, dataProvider = "MONGO" )`<br/>
`@SelevanceDB(source = "testcollection")`<br/>

And after execution the result will looks like this -<br/>

![Mongo Result](http://lh5.googleusercontent.com/-0QxENRbOXAY/VUYj5Erbi6I/AAAAAAAABd0/vc1_jxUe0MY/w701-h139-no/image2.png)
