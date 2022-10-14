This page contains instructions on how to use the ShapeChange Add-In for Enterprise Architect.
For installation instructions, please see the [Installation](https://github.com/kartverket/ShapeChange-Add-In/wiki/Installation) page.

# Generate an XSD
1. Open an Enterprise Architect project and select a package with the "ApplicationSchema" stereotype:  
![image](https://user-images.githubusercontent.com/53507304/195597182-f29d9e2c-e2f6-4c32-a3ab-5178937fb9f7.png)

2. Right click the ApplicationSchema, select "Specialize" -> "ShapeChange" -> "Transform":  
![image](https://user-images.githubusercontent.com/53507304/195597046-73c855e1-d347-4af7-be46-9801d2f28278.png)

3. Click on the transform-button, and wait for completion of the process.  
![image](https://user-images.githubusercontent.com/53507304/195603458-0c9a3046-e906-41fe-867e-ad1d15d9fc91.png)

4. A report will be opened in your default web browser. If the process was successful, at the end of the report, in the Results section, the schema is accessible.  
![image](https://user-images.githubusercontent.com/53507304/195624136-4ff0fcc9-51c8-4b48-b59f-176be88d1357.png)


# Targets
![image](https://user-images.githubusercontent.com/53507304/195777116-24d2911c-9597-45d8-9e8b-1cb3b1288d50.png)  

**Make GML Schema (xsd):** Check this box to enable generation of an xsd for the selected ApplicationSchema. ([https://shapechange.net/targets/xsd/](https://shapechange.net/targets/xsd/))  

**Generate documentation (FeatureCatalogue):** Enables the Feature Catalogue target output ([https://shapechange.net/targets/feature-catalogue/](https://shapechange.net/targets/feature-catalogue/))  

**Make external codelists:** Enables the GML Codelist Dictionary functionality ([https://shapechange.net/targets/dictionaries/gml-codelist-dictionary/](https://shapechange.net/targets/dictionaries/gml-codelist-dictionary/))  


# Tabs
## Project Properties
Displays an overview of the project properties.  
![image](https://user-images.githubusercontent.com/53507304/195777481-ab44051d-c646-4e25-b242-f6e2e80cd3e0.png)  
The only editable field, "Shapechange jar" allows the user to override the path to the ShapeChange.jar file. There are, however, no guarantees that a version of ShapeChange different from the one included in this repo will run correctly.

## Log
Logging output from ShapeChange is displayed here.  
![image](https://user-images.githubusercontent.com/53507304/195614354-5d59000b-0d5b-4dd4-9718-dd44d6fe6ec9.png)

## FeatureCatalogue
If [Generate documentation (FeatureCatalogue)](https://github.com/kartverket/ShapeChange-Add-In/wiki/_new#generate-documentation-featurecatalogue) is selected, this section can be used to configure the produced documentation.  
![image](https://user-images.githubusercontent.com/53507304/195777895-19415c30-7d25-402c-8b5f-d212a6f6aab0.png)    
**Format:** Select which file-format to produce the documentation in.  
**Description:** Defaults to the text entered in Notes for the selected package.  
**Producer:** Defaults to the value of the tag "SOSI_produsent".  
**Version date:** Defaults to the current date.  
**Templ. directory:** Defaults to the path to the built-in template file.  
**Templ. filename:** Defaults to the built-in template file.  
**Include diagrams:** [https://shapechange.net/targets/feature-catalogue/#includeDiagrams](https://shapechange.net/targets/feature-catalogue/#includeDiagrams)  
**Include voidable:** [https://shapechange.net/targets/feature-catalogue/#includeVoidable](https://shapechange.net/targets/feature-catalogue/#includeVoidable)  
**Include title:** [https://shapechange.net/targets/feature-catalogue/#includeAlias](https://shapechange.net/targets/feature-catalogue/#includeAlias)  
**Feature term:** [https://shapechange.net/targets/feature-catalogue/#featureTerm](https://shapechange.net/targets/feature-catalogue/#featureTerm)

# Settings
![image](https://user-images.githubusercontent.com/53507304/195622109-811e812a-4830-4788-b9b4-6102f16a9bb6.png)  
**Java 11 runtime:** Path to the JRE 11 runtime executable  
**Log report level:** Select verbosity of the logging output.  
**Proxy host:** If needed, specify the proxy host for the JVM.   
**Proxy port:** If needed, specify the procy port for the JVM.
