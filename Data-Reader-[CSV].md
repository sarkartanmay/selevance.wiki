Reading TestData [ CSV File] – <br/>
We need to put our csv file in the following folder path (src\test\resources\data) <br/>
![Structure](http://lh4.googleusercontent.com/-FI40wwD_p9E/VTuKFy1yjgI/AAAAAAAABXM/1CdEvIbD3k0/w222-h239-no/image1.png)

Now before our test method we need to provide the following annotation <br/>
`@Test(description = "Sample Test case with CSV Test data", dataProviderClass= DataReader.class,dataProvider = "STANDARD" )`<br/>
`@SELEVANCEDATA(file = "src/test/resources/data/data1.csv")`

Where we need to mention file location.

The CSV may contain the following set of data 

![csv file](http://lh4.googleusercontent.com/-I7dyRhzYiCw/VTuKF-YOmjI/AAAAAAAABXI/Zh3NvucE1L8/w249-h87-no/image2.png)