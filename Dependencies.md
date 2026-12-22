ez-vcard requires Java **1.8** or above.

ez-vcard uses the following dependencies.  Many can be excluded, depending on the kind of vCard formats your application requires. 

**[vinnie](https://github.com/mangstadt/vinnie)** *required*  
Maven coordinates: `com.github.mangstadt:vinnie:3.0.0`  
A lightweight library that reads and writes "vobject" data (vCard and iCalendar).

**[jsoup](http://jsoup.org)** *optional*  
Maven coordinates: `org.jsoup:jsoup:1.24.1`  
HTML parser used for parsing hCards (HTML-encoded vCards).

**[FreeMarker](http://freemarker.org)** *optional*  
Maven coordinates: `org.freemarker:freemarker:2.3.35`  
Templating library used for creating HTML pages that contain hCards (HTML-encoded vCards).

**[Jackson](http://jackson.codehaus.org)** *optional*  
Maven coordinates: `com.fasterxml.jackson.core:jackson-core:2.23.1`  
JSON library used for parsing and writing jCards (JSON-encoded vCards).

Maven-enabled projects can exclude dependencies like so:

```xml
<dependency>
  <groupId>com.googlecode.ez-vcard</groupId>
  <artifactId>ez-vcard</artifactId>
  <version>...</version>
  <exclusions>

    <!-- hCard functionality not needed -->
    <exclusion>
      <groupId>org.jsoup</groupId>
      <artifactId>jsoup</artifactId>
    </exclusion>
    <exclusion>
      <groupId>org.freemarker</groupId>
      <artifactId>freemarker</artifactId>
    </exclusion>

    <!-- jCard functionality not needed -->
    <exclusion>
      <groupId>com.fasterxml.jackson.core</groupId>
      <artifactId>jackson-core</artifactId>
    </exclusion>

  </exclusions>
</dependency>
```