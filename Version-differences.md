### Address labels

**Versions 2.1 and 3.0**  
Address labels are stored in their *own property* called `LABEL`.  This property is expected to have the same `TYPE` parameters as its associated `ADR` property as a way to tell which `ADR` property it belongs to.  Below is an example of such a pairing.

```
ADR;TYPE=home:;;123 Main St;New York;NY;12345;USA
LABEL;TYPE=home:123 Main St\nNew York, NY 12345
```

**Version 4.0**  
Address labels are stored in a *parameter* called `LABEL`, which is assigned to its associated `ADR` property.  Below is an example of an `ADR` property with a `LABEL` parameter.

```
ADR;TYPE=home;LABEL="123 Main St\nNew York, NY 12345":;;123 Main St;New York;NY;12345;USA
```

**ez-vard**  
ez-vcard takes version 4.0's approach and stores an address's label as a `LABEL` *parameter*.  Therefore, to assign a label to an address, call the [`Address.setLabel()`][setLabel] method (newline characters are automatically escaped).

```java
Address adr = new Address();
adr.setStreetAddress("123 Main St");
adr.setLocality("New York");
adr.setRegion("NY");
adr.setPostalCode("12345");
adr.setCountry("USA");
adr.setLabel("123 Main St\nNew York, NY 12345");
```

Similarly, to get an address's label, call the [`Address.getLabel()`][getLabel] method.

```java
VCard vcard = ...
Address adr = vcard.getAddresses().get(0);
String label = adr.getLabel();
```

When parsing version 2.1 and 3.0 vCards, ez-vcard automatically converts all `LABEL` properties to `LABEL` parameters and assigns the parameter to its proper `ADR` property.  When writing a version 2.1 or 3.0 vCard, ez-vcard automatically writes all `LABEL` parameters as properties instead of parameters.

Note that, when parsing a vCard, if ez-vcard cannot determine which `ADR` property a `LABEL` property belongs to, it unmarshals the label as an "orphaned label".  To get the orphaned labels in a vCard, call the [`VCard.getOrphanedLabels()`][getOrphanedLabels] method.

### TYPE=pref vs PREF=1

If you have multiple instances of a specific piece of contact information, such as multiple email addresses, it is possible to specify which one is the most preferred.

**Versions 2.1 and 3.0**  
This is done by assigning a `TYPE=pref` parameter to the property.  This signifies that this piece of contact information is the most preferred out of all the other properties with the same name.

In the example below, the user has marked his work email address as his most preferred email address.

```
EMAIL;TYPE=home:johndoe@gmail.com
EMAIL;TYPE=work;TYPE=pref:jdoe@company.com
EMAIL:john.doe@college.edu
```

**Version 4.0**  
This version replaces the `TYPE=pref` parameter with a `PREF` parameter.  This parameter takes a number as its value.  The lower the number, the more preferred the contact information is.

In the example below, the user has marked his work email address as his most preferred email address, followed by his home email address and his school email address.

```
EMAIL;TYPE=home;PREF=2:johndoe@gmail.com
EMAIL;TYPE=work;PREF=1:jdoe@company.com
EMAIL;PREF=3:john.doe@college.edu
```

**ez-vcard**  
ez-vcard allows the use of both parameters in its data model.  However, it only uses one of the parameters when serializing the vCard.

If a property uses `TYPE=pref` parameter, and the vCard is being written under version 4.0, then all `TYPE=pref` parameters will be converted to `PREF=1` parameters.

If a property uses `PREF` parameters, and the vCard is being written under versions 2.1 or 3.0, then it will convert the `PREF` parameter that has the lowest value to a `TYPE=pref` parameter.  All other `PREF` parameters will be removed.

### ALTID

vCard version 4.0 supports **alternative representations** of properties.  This means that you can have multiple instances of the same property whose values all the mean the same thing, but are just represented differently.  Properties with the same name and the same `ALTID` parameter are considered to have alternative representations of the same value.

For example, a vCard may contain multiple `NOTE` properties that each have the same `ALTID`. This means that each `NOTE` contains a different representation of the same information. In the example below, the first three `NOTE`s have the same `ALTID`. They each contain the same message, but each is written in a different language. The other `NOTE`s have different (or absent) `ALTID`s, which means they are not associated with the top three.

```
NOTE;ALTID=1;LANGUAGE=en:Hello world!
NOTE;ALTID=1;LANGUAGE=fr:Bonjour tout le monde!
NOTE;ALTID=1;LANGUAGE=es:¡Hola, mundo!
NOTE;ALTID=2;LANGUAGE=de:Meine Lieblingsfarbe ist blau.
NOTE;ALTID=2;LANGUAGE=en:My favorite color is blue.
NOTE:This vCard will self-destruct in 5 seconds.
```

Properties that support alternative representations have special methods in the [`VCard`] class that allow you to add groups of alternative representation property instances.  These methods end in "Alt" and accept a collection of property objects (for example [`VCard.addNoteAlt()`][addNoteAlt]).  When these methods are used, an appropriate `ALTID` parameter value is automatically generated and assigned to each of the properties.  The example below adds some alternative representation `NOTE` properties to a vCard.

```java
VCard vcard = new VCard();

Note hello1 = new Note("Hello world!");
hello1.setLanguage("en");
Note hello2 = new Note("Bonjour tout le monde!");
hello2.setLanguage("fr");
Note hello3 = new Note("¡Hola, mundo!");
hello3.setLanguage("es");
vcard.addNoteAlt(hello1, hello2, hello3);

Note color1 = new Note("Meine Lieblingsfarbe ist blau.");
color1.setLanguage("de");
Note color2 = new Note("My favorite color is blue.");
color2.setLanguage("en");
vcard.addNoteAlt(color1, color2);

Note selfDestruct = new Note("This vCard will self-destruct in 5 seconds.");
vcard.addNote(selfDestruct);

```

[getLabel]: http://mangstadt.github.io/ez-vcard/javadocs/latest/ezvcard/property/Address.html#getLabel()
[setLabel]: http://mangstadt.github.io/ez-vcard/javadocs/latest/ezvcard/property/Address.html#setLabel(java.lang.String)
[getOrphanedLabels]: http://mangstadt.github.io/ez-vcard/javadocs/latest/ezvcard/VCard.html#getOrphanedLabels()
[addNoteAlt]: http://mangstadt.github.io/ez-vcard/javadocs/latest/ezvcard/VCard.html#addNoteAlt(ezvcard.property.Note...)
[`VCard`]: http://mangstadt.github.io/ez-vcard/javadocs/latest/index.html?ezvcard/VCard.html