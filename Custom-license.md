To add a custom license, all you have to do is **create a license object**:

```java
val license = License("CUSTOM_LIC", customLicenseHtmlContent)
```

And **add it to the library**:

```java
.setLibrary(Library("Example Library",
        "https://github.com/marcoscgdev",
        license))
```

**NOTE:** Use a **meaningful license code**. If you want to add for example the _Universal Permissive License v1_, use **"UPL1"** as license code.

The html content should be the **license notice text**. [This website](https://opensource.org/) can help you with that.