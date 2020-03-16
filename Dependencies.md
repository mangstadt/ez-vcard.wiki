ez-vcard requires Java **1.5** or above (with some exceptions, see below).

ez-vcard uses the following dependencies.  Many can be excluded, depending on the kind of vCard formats your application requires. 

**[vinnie](https://github.com/mangstadt/vinnie)** *required*  
Maven coordinates: `com.github.mangstadt:vinnie:2.0.2`  
A lightweight library that reads and writes "vobject" data (vCard and iCalendar).

**[jsoup](http://jsoup.org)** *optional*  
Maven coordinates: `org.jsoup:jsoup:1.13.1`  
HTML parser used for parsing hCards (HTML-encoded vCards).

**[FreeMarker](http://freemarker.org)** *optional*  
Maven coordinates: `org.freemarker:freemarker:2.3.30`  
Templating library used for creating HTML pages that contain hCards (HTML-encoded vCards).

**[Jackson](http://jackson.codehaus.org)** *optional*  
Maven coordinates: `com.fasterxml.jackson.core:jackson-core:2.10.3`  
JSON library used for parsing and writing jCards (JSON-encoded vCards). Requires a 1.6 JVM.

**[Apache Commons Codec](http://commons.apache.org/codec/)**  
Maven coordinates: `commons-codec:commons-codec:1.10`  
Utility library providing common decoder/encoder algorithms. Selected portions of this library's source code have been inserted directly into the ez-vcard code base in order to resolve an Android compatibility issue (see [this discussion](https://groups.google.com/forum/?fromgroups=#!topic/ez-vcard-discuss/w2TK7yetwr8)).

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