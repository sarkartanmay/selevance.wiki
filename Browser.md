Read browser From Property file –

The folder structure for default “config.property” file must be – “src\test\resources\config.property”

![Folder Structure](http://lh6.googleusercontent.com/-MnuRCu2jN4U/VTUIjE4jXpI/AAAAAAAABVo/eNdLkPEU02U/w266-h277-no/image1.png)

### Run with Default Browser
We can use the following browser to execute our test (Firefox,InternetExplorer,ANDROIDFF).
The declaration should be like – <br/>
`#------------------ Use Browser ---------------------`<br/>
`browser=Firefox`<br/>
`#browser=InternetExplorer`<br/>
`#browser=ANDROIDFF`<br/>

Just uncomment the line which is required and comment others.
Incase if we don’t want to use property file, just provide the VM args parameter “browser=Firefox”

### Run with Specific Version
If we want to run specific version of Firefox (portable version to check version to version compiatability) then we need to use the following property (browserPath=)  : 

`#------------------ For specific Browser Version ----------------------`<br/>
`#browserPath=E:/Firefox/25/FirefoxPortable.exe`<br/>
Same thing can be done via VM args as “browserPath=E:/Firefox/25/FirefoxPortable.exe”

### Run in Grid
TO run our test script on grid we need to use the following parameter(grid=) in our config file :
`#------------------ Use Grid URL ---------------------`<br/>
`#GRID Details`<br/>
`#grid=http://127.0.0.1:5555/wd/hub`<br/>

For VM args it also “grid=http://127.0.0.1:5555/wd/hub”

## Different property file
This framework also support different property file in any other location under resource, like -“src\test\resources\executor\*.property”
Where “*.property” indicate any named property file(s).
In this example we defined 3 property file and we are using those 3 file from a testng-xml called “Regression_Set_01.xml”

[Structure](http://lh6.googleusercontent.com/-1f0I4GHCYP4/VTUIjMFw1RI/AAAAAAAABVs/muhAQJecQPQ/w203-h90-no/image2.png)

And the sample xml is – 

`<?xml version="1.0" encoding="UTF-8"?>`<br/>
`<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">`<br/>
`<suite name="Suite-Set-1" parallel="tests" thread-count="4"> `<br/>
`  <test verbose="2" name="Test-Set-2">`<br/>
`  	<parameter name="propconfig" value="executor/configFF.properties" />`<br/>
`    <classes>`<br/>
`      <class name="org.openqa.selevance.Sample">`<br/>  
`      <methods>`<br/>
`      	<include name="doTest" />`<br/>
`      </methods>`<br/>    
`      </class>`<br/>
`    </classes>`<br/>
`  </test>`<br/>
`  <test verbose="2" name="Test-Set-3">`<br/>
`  	<parameter name="propconfig" value="executor/configAEUM.properties" />`<br/>
`    <classes>`<br/>
`      <class name="org.openqa.selevance.Sample">`<br/>
`      <methods>`<br/>
`      	<include name="doTest" />`<br/>
`      </methods>`<br/>
`      </class>`<br/>
`    </classes>`<br/>
`  </test>`<br/>
`</suite>`<br/>

For this 2 set of “test” it will read configuration from “propconfig” parameter’s value and execute accordingly.
We just need to add a @BeforeMethod in our class and declare a global variable. Like – 

protected String globalConfig;
<pre>	
	protected String globalConfig;	
	@BeforeMethod
	@Parameters({ "propconfig" })
	void setBrowser(@Optional String config){
		globalConfig = config;		
	}
</pre>

And in @Test we need to pass the parameter in “Plus” like – <br/>
`Plus plus = new Plus(globalConfig);`

And the result should be looks like – <br/>

[TestNG Result](http://lh6.googleusercontent.com/-f56xGMbl4FA/VTUIkO_AXfI/AAAAAAAABV0/PrPzmjXNUaA/w701-h239-no/image3.png)
