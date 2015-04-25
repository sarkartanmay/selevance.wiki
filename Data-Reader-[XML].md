Reading TestData [ XML File] –
We need to put our xml file in the following folder path (src\test\resources\data)

![Folder](http://lh4.googleusercontent.com/-oJba0LqBndU/VTZ-_PS4mmI/AAAAAAAABWg/TecZ2_Upiao/w211-h239-no/image1.png)

Now before our test method we need to provide the following annotation<br/>
`@Test(description = "Sample Test case with XML Test data",dataProviderClass= DataReader.class,dataProvider= "STANDARD")`<br/>
`@SELEVANCEDATA(file = "src/test/resources/data/data1.xml")`

Where we need to mention file location.

The XML may contain the following set of data 

![XML File](http://lh3.googleusercontent.com/-2rqcdIWVsx0/VTZ--_7Kn2I/AAAAAAAABWc/Z5_o1XLt0mM/w318-h186-no/image2.png)

Note : The test set node name should be “test”