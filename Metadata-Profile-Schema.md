### Profile item information

* displayName (optional)
    * Used for wizard display purposes
    * Can use the attributeName if not provided
* attributeName (required)
    * attribute name used in the netCDF file
* description (optional)
    * Used for wizard display help tool tips, translates into (metadata) Group name within the netCDF-4 file.
* metadataType (optional)
    * Data type (float, int, string, etc.) of the metadata value.
* metadataGroup (optional)
    * Used to categorize item in wizard display
* complianceLevel (optional): required, recommended, additional
    * If this attribute is missing, this metadata item will default to 'additional'


### Known metadata profiles
* OIIP
* CF
* ACDD
* NCEI