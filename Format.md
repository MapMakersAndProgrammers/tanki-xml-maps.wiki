Tanki Online XML map format.

# Versions
Tanki Online has used multiple different XML formats for maps over time with many different and similar features. All maps start with the `map` root tag and usually have a `version` attribute:
```xml
<map version="myMapVersion">
    <!-- Version specific data -->
</map>
```
## version 1.0
Exportable by AlternativaEditor.
## version 1.0.Light
Exportable by AlternativaEditor.
## version 2.0
Uses an index based system which defines objects once and then references them by index instead of having many copies; this version also supports lightmapping.
## version 3.0
Similar to version 2.0 but without lightmaps, exportable by AlternativaEditor.
## version 4.0
Used for some tutorial levels.