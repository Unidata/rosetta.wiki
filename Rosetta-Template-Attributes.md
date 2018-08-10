Information contained in the Rosetta template.  

### Rosetta Template
<table>
 <tr>
  <th> Attribute </th>
  <th> Data type </th>
  <th> Notes </th>
 </tr>
 <tr>
  <td> cfType </td>
  <td> String </td>
  <td>  </td>
 </tr>
 <tr>
  <td> platform </td>
  <td> String </td>
  <td>  </td>
 </tr>
 <tr>
  <td> community </td>
  <td> String </td>
  <td>  </td>
 </tr>
 <tr>
  <td> headerLineNumbers </td>
  <td> List&lt;Integer&gt; </td>
  <td> The line numbers, not the actual header lines.  </td>
 </tr>
 <tr>
  <td> delimiter </td>
  <td> String </td>
  <td> Only permitting one delimiter String at this time. </td>
 </tr>
 <tr>
  <td> format </td>
  <td> String </td>
  <td> custom, geoCSV, eTuff, eolSC, etc. </td>
 </tr>
 <tr>
  <td> variableInfoList </td>
  <td>  List&lt;VariableInfo&gt; </td>
  <td> 
     See <a href="https://github.com/Unidata/rosetta/wiki/Rosetta-Template-Attributes#variableinfo-object-information">VariableInfo</a> object information below.
  </td>
 </tr>
 <tr>
  <td> globalMetadata<a href="#global">*</a> </td>
  <td> List&lt;Attribute&gt; </td>
  <td> The following data item will be contained in an <a href="https://github.com/Unidata/thredds/blob/636f4951047badcf8500b6a27cb45c4df36d405f/cdm/src/main/java/ucar/nc2/Attribute.java">Attribute</a> object: <p>

* name: value, type (where type = String, int, float, etc.)
  </td>
 </tr>
 <tr>
  <td> templateVersion </td>
  <td> String </td>
  <td></td>
 </tr>
 <tr>
  <td> creationDate </td>
  <td> String </td>
  <td> ISO 8601 Notation (e.g. yyyy-mm-ddThh:mm:ss.ffffff) </td>
 </tr>
 <tr>
  <td> serverId </td>
  <td> String </td>
  <td> name, URL, and IP? (maybe define a name in `application.properties`?)  </td>
 </tr>
 <tr>
  <td> rosettaVersion </td>
  <td> String </td>
  <td></td>
 </tr>
</table>

<a name="global">*</a> Global metadata from [given metadata profile](https://github.com/Unidata/rosetta/wiki/Metadata-Profile) (currently CF and NCEI by default)
                             
#### VariableInfo Object Information

The VariableInfo class contains variable-specific information.  Proposed instance variables for this class:
<pre>
public class VariableInfo {

    private int columnId;
    private String name;
    private List&lt;Attribute&gt; rosettaControlMetadata;
    private List&lt;Attribute&gt; variableMetadata;

   ...
}
</pre>

<table>
 <tr>
  <th> Attribute </th>
  <th> Data type </th>
  <th> Notes </th>
 </tr>
 <tr>
  <td> columnId </td>
  <td> int </td>
  <td> The id of the column in the CSV file. </td>
 </tr>
 <tr>
  <td> name </td>
  <td> String </td>
  <td> The assigned name of the metadata (DEFAULT: `DO_NOT_USE`). </td>
 </tr>
 <tr>
  <td> rosettaControlMetadata </td>
  <td> List&lt;Attribute&gt;  </td>
  <td> The following data items will be contained in <a href="https://github.com/Unidata/thredds/blob/636f4951047badcf8500b6a27cb45c4df36d405f/cdm/src/main/java/ucar/nc2/Attribute.java">Attribute</a> objects:

* type: String (int, float, String)
* coordinateVariable: boolean
* coordinateVariableType: String (lat, lon, depth, height, time (full, rel, dateOnly, timeOnly)

   </td>
 </tr>
 <tr>
  <td> variableMetadata<a href="#var">*</a> </td>
  <td> List&lt;Attribute&gt;  </td> 
  <td> The following data item will be contained in an <a href="https://github.com/Unidata/thredds/blob/636f4951047badcf8500b6a27cb45c4df36d405f/cdm/src/main/java/ucar/nc2/Attribute.java">Attribute</a> object: 

* name: value, type (where type = String, int, float, etc.)
  </td>
 </tr>
</table>
       
<a name="var">*</a> Variable metadata: [base set](https://github.com/Unidata/rosetta/wiki/Base-Set-Variable-Metadata) + extra from [given metadata profile](https://github.com/Unidata/rosetta/wiki/Metadata-Profile) (currently CF and NCEI by default)

If the user chooses to not use a column of data, `name` will be set to `DO_NOT_USE`, the `columnId` set appropriately, and `rosettaControlMetadata` and `variableMetadata` will not be set.