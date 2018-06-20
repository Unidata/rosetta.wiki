Information contained in the Rosetta template.  
(Templates will differ for known file types and custom file types.)

### Custom File Type Template
* cfType: String
* platform: String
* community: String
* headerLineNumbers: List\<String\>
* delimiter: String
* variableInformation:

    * rosettaControlMetadata: List\<Attribute\>

        The following data items will each be contained in Attribute objects: 
        * type: String (int, float, String)
        * coordinateVariable: boolean
        * coordinateVariableType: String (lat, lon, depth, height, time (full, rel, dateOnly, timeOnly)

    * variableMetadata:  List\<Attribute\>
       
        The following data item will be contained in an Attribute object: 
        * name: value,type (type is the data type of the value.  E.g., String, int, float, etc.)

        Variable metadata: base set + extra from [given metadata profile](https://github.com/Unidata/rosetta/wiki/Metadata-Profile) (currently CF by default)


* globalMetadata: List\<Attribute\>
 
    The following data item will be contained in an Attribute object:

    * name: value,type (type is the data type of the value.  E.g., String, int, float, etc.)

    Global metadata from [given metadata profile](https://github.com/Unidata/rosetta/wiki/Metadata-Profile) (currently CF by default)
       

### Known File Type Template
* format: Sting (geoCSV, eTuff, eolSC, etc.)
* globalMetadata: List\<Attribute\>
 
    The following data item will be contained in an Attribute object:

    * name: value,type (type is the data type of the value.  E.g., String, int, float, etc.)

    Global metadata from [given metadata profile](https://github.com/Unidata/rosetta/wiki/Metadata-Profile) (currently CF by default)
       



### Providence Information
Added to both known and custom file type templates
* templateVersion: String
* creationDate: String
* serverId: String (name, URL, IP?)
* rosettaVersion: String