Reading TestData [ Google SpreadSheet] –

We need to create a Google spreadsheet test data for this purpose. 
The normal url of a spreadsheet will looks like – 

`https://docs.google.com/spreadsheets/d/1pozGdNeEYBm9kJ44JKYAcwOCmLoxshMcHErZoOJc81A/edit#gid=0`

Here we need only “**1pozGdNeEYBm9kJ44JKYAcwOCmLoxshMcHErZoOJc81A**” – this value

The sample spreadsheet looks like – <br/>
![GSpreadSheet](http://lh5.googleusercontent.com/-eBwN_hF4N30/VURIzZju9nI/AAAAAAAABao/EgSKhPV_U8I/w477-h249-no/image1.png)

Now open “config.property” file and provide the following information on it.

`#----------------- Google Spread Sheet --------------`<br/>
`GID=mymailid@gmail.com`<br/>
`GPW=mypassword`<br/>

Now before our test method we need to provide the following annotation <br/>
`@Test(description = "Sample Test case with Google Spreadsheet Test data",dataProviderClass= TestData.class,dataProvider = "GOOGLE" )`<br/>
`@SelevanceDB(source = "1pozGdNeEYBm9kJ44JKYAcwOCmLoxshMcHErZoOJc81A")`<br/>

And after execution the result will looks like this -

![Result](http://lh6.googleusercontent.com/-Ua25sfc6_Us/VURIzSbjRMI/AAAAAAAABac/1tv9NPu3M2M/w702-h144-no/image2.png)<br/>

Note: currently we are retrieving data only from first sheet.


Issue:

First time you may not able to access your google spread sheet due to security issue. And google may also send you an email regarding this issue. Like – <br/>

![notification](http://lh3.googleusercontent.com/-ELOtuuB7vtA/VURIzUn60SI/AAAAAAAABak/ZLtbe0KmbnE/w558-h100-no/image3.png)

To access your spreadsheet you need to go the following link -

<a href="https://www.google.com/settings/security/lesssecureapps" target="_blank" >`https://www.google.com/settings/security/lesssecureapps`</a>

And turn on “Less secure Apps” access level – <br/>

![less secure](http://lh3.googleusercontent.com/-T6whq66JggY/VURI0Iw-GdI/AAAAAAAABas/X8kCItlfLKg/w702-h280-no/image4.png)

Be careful with this approach.