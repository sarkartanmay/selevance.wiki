Reading TestData [ JSON File] –<br/>
We need to put our json file in the following folder path (src\test\resources\data) <br/>
![File Structure](http://lh4.googleusercontent.com/-bTYLnJvFNLE/VTuKY5Y9ehI/AAAAAAAABXo/c11aQQ7-tvY/w222-h239-no/image1.png)

Now before our test method we need to provide the following annotation<br/>
`@Test(description = "Sample Test case with JSON Test data",dataProviderClass= DataReader.class, dataProvider = "STANDARD" )`<br/>
`@SELEVANCEDATA(file = "src/test/resources/data/data1.json")`<br/>

Where we need to mention file location.

The JSON may contain the following set of data <br/>

![Json File](http://lh4.googleusercontent.com/-lu9WNjSkTPE/VTuKY2JjPTI/AAAAAAAABXs/mcFBsaR5Q_Q/w322-h214-no/image2.png)