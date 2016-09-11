## Install selevance from [JitPack](https://jitpack.io/#sarkartanmay/selevance)
1. Add the **jitpack repository** in your pom.xml - <br/>
`<repositories>`<br/>
    &emsp;&emsp;`<repository>`<br/>
    &emsp;&emsp;&emsp;&emsp;`<id>jitpack.io</id>`<br/>
    &emsp;&emsp;&emsp;&emsp;`<url>https://jitpack.io</url>`<br/>
    &emsp;&emsp;`</repository>`<br/>
`</repositories>`<br/>
3. Add the **dependency**<br/>
`<dependency>`<br/>
    &emsp;&emsp;`<groupId>com.github.sarkartanmay</groupId>`<br/>
    &emsp;&emsp;`<artifactId>selevance</artifactId>`<br/>
    &emsp;&emsp;`<version>x.x.x</version>`<br/>
`</dependency>`<br/>

## Install selevance in maven.

To install selevance to your maven repository , you need to follow the steps  -

1. Downlaod the latest version of jar file from [selevance release](https://github.com/sarkartanmay/selevance/releases/latest).
2. Now open cmd and provide the following command <br/>
mvn install:install-file -Dfile=D:\tan\selevance-vx.x.x.jar -DgroupId=org.openqa.selevance -DartifactId=selevance -Dversion=x.x.x -Dpackaging=jar

![Selevance Installation via maven](http://lh5.googleusercontent.com/-ODMSWwi76zY/VTRjRRig7WI/AAAAAAAABTg/HHW1V4G4MDE/w628-h322-no/mvn.jpg)

Now your local maven repository has selevance framwork.

## Add Dependency in POM

Now add the following dependency in POM -


`<dependency>`<br/>
    &emsp;&emsp;`<groupId>org.openqa.selevance</groupId>`<br/>
    &emsp;&emsp;`<artifactId>selevance</artifactId>`<br/>
    &emsp;&emsp;`<version>x.x.x</version>`<br/>
`</dependency>`<br/>


Or, if you don't want to install 'selevance' inside your maven local repository, just download the Jar file from the [latest release](https://github.com/sarkartanmay/selevance/releases/latest) and put it inside project's lib folder. Now use the following dependency line - 

`<dependency>`<br/>
    &emsp;&emsp;`<groupId>org.openqa.selevance</groupId>`<br/>
    &emsp;&emsp;`<artifactId>selevance</artifactId>`<br/>
    &emsp;&emsp;`<version>x.x.x</version>`<br/>
    &emsp;&emsp;`<scope>system</scope>`<br/>
    &emsp;&emsp;`<systemPath>${basedir}/lib/selevance-vx.x.x.jar</systemPath>`<br/>
`</dependency>`<br/>
