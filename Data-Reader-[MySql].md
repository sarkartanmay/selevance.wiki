Reading TestData [MySql] –

We need to create a MySql database for test data purpose. And under this database create one table for test data.

Say for example the Database named as “testngdb” and under it, there is table called “testdata”

![MySql](http://lh5.googleusercontent.com/-FANDICv3P-8/VUO8A-MxJvI/AAAAAAAABYU/2_AJLgdqryY/w645-h307-no/image1.png)

Now open “config.property” file and provide the MySql information on it.

`#----------------- MySql --------------------`<br/>
`Host=localhost`<br/>
`User=myusername`<br/>
`Password=mypassword`<br/>
`Database=testngdb`<br/>

Now before our test method we need to provide the following annotation <br/>
`@Test(description = "Sample Test case with MysSql Test data", dataProviderClass= TestData.class,
dataProvider = "MYSQL" )`<br/>
`@SelevanceDB(source = "testdata")`


Now our Test Case can access all the testdata from MySql database.
