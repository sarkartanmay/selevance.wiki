### Reading TestData [ Excel (xlsx or xls) File] –

We need to put our excel file in the following folder path (src\test\resources\data)


![Folder Structure](http://lh6.googleusercontent.com/-pFUTrjsvudY/VTT32ato12I/AAAAAAAABUI/uJdwolONhAU/w266-h277-no/image1.png)

Now before our test method we need to provide the following annotation<br/>

`@Test(description = "Sample Test case with XLSX Test data", dataProviderClass= TestData.class, dataProvider = "STANDARD" )`<br/>
`@SelevanceBasic(file = "src/test/resources/data/data1.xlsx",sheet ="Sheet2")`

Where we need to mention file location and sheet name.

The excel may contain the following set of data 

![Data1](http://lh3.googleusercontent.com/-X4jTLzg42as/VTT32TshLZI/AAAAAAAABUQ/BCr65teCz7w/w286-h122-no/image2.png)

The testcase will itarate 4 time with the above 4sets of data assuming 1st row is the header.

If we want to use specific row (which should be marked as yes in the begining) then we need to use the following annotation –<br/>

`@Test(description = "Sample Description",dataProviderClass= TestData.class,dataProvider= "STANDARD")`<br/>
`@SelevanceBasic(file = "src/test/resources/data/data1.xlsx",sheet ="Sheet2",format ="FIRSTYES")`

The extra parameter is `format=“FIRSTYES”`
And the sample excel will looks like – 

![Data2](http://lh4.googleusercontent.com/-Osx258TNczU/VTT32VolakI/AAAAAAAABUU/-2YR1sgPbHA/w392-h123-no/image3.png)

After executing the set we will get this type of output in TestNG

![TestNG Result](http://lh5.googleusercontent.com/-z4PUiTMuJps/VTUG8DP2qlI/AAAAAAAABVQ/V-5Vorck8s8/w701-h142-no/im.png)

Note : No need to worry about “xlsx” and “xls” format. The parameter should be same for both file. You just need to provide proper extension on “file” parameter. The framework will automatically handle the file format.
Like for "xlsx" :- `file = "src/test/resources/data/data1.xlsx"` and for "xls" :- `file = "src/test/resources/data/data1.xls"`