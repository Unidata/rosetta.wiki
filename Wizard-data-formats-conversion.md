
<table>
 <thead>
  <tr>
   <th> 
    Wizard Step
   </th>
   <th> 
    Variable Name
   </th>
   <th> 
    Variable Value(s)
   </th>
   <th> 
    Source
   </th>
   <th> 
    Form-Backing Object
   </th>
   <th> 
    Comments
   </th>
   <th> 
    DB Table
   </th>
  </tr>
 </thead>
 <tbody>

  <tr>
   <td> 
    cfType
   </td>
   <td> 
    cfType
   </td>
   <td> 
    <ul>
     <li>Trajectory</li>
     <li>Radiosonde</li>
     <li>Wind_Profiler</li>
     <li>Aircraft</li>
     <li>Moored_Buoy</li>
     <li>CTD_Sonde</li>
     <li>Glider</li>
     <li>eTag</li>
    </ul>
   </td>
   <td> 
    User input 
   </td>
   <td>
    WizardData
   </td>
   <td> 
    Values taken from platforms.xml resource file.  Whitespace replaced with '_'
   </td>
   <td>
    wizardData
   </td>
  </tr>
  <tr>
   <td> 
    cfType
   </td>  
   <td> 
    cfType
   </td>
   <td> 
    <ul>
     <li>Trajectory</li>
     <li>Profile</li>
     <li>Time_Series</li>
    </ul>
   </td>
   <td> 
    User input <br> -OR- <br>derived if platform is the input
   </td>
   <td>
    WizardData
   </td>
   <td>
    Values taken from cfTypes.xml resource file.  Whitespace replaced with '_'
   </td>
   <td>
    wizardData
   </td>
  </tr>
  <tr>
   <td> 
    cfType
   </td>  
   <td> 
    community
   </td>
   <td> 
    <ul>
     <li>Physical Ocean Sciences</li>
     <li>Atmospheric Sciences</li>
     <li>Bio-Logging</li>
    </ul>
   </td>
   <td> 
    Derived from submitted platform variable value
   </td>
   <td>
    WizardData
   </td>
   <td>
    Values taken from platforms.xml resource file
   </td>
   <td>
    wizardData
   </td>
  </tr>
  <tr>
   <td> 
    cfType
   </td>  
   <td> 
    metadataProfile
   </td>
   <td> 
    <ul>
     <li>CF</li>
     <li>ACDD</li>
     <li>eTuff</li>
     <li>NCEI</li>
    </ul>
   </td>
   <td> 
    User input<br> -OR- <br>derived from community attribute value if platform is the input
   </td>
   <td>
    WizardData
   </td>
   <td>
    Values taken from metadataProfiles.xml resource file
   </td>
   <td>
    wizardData
   </td>
  </tr>


  <tr>
   <td> 
    file upload
   </td>  
   <td> 
    dataFileType
   </td>
   <td> 
    <ul>
     <li>Custom File Type</li>
     <li>EOL Composite Sounding File</li>
     <li>GeoCSV</li>
     <li>eTUFF</li>
    </ul>
   </td>
   <td> 
    User input
   </td>
   <td>
    UploadedFileCmd
   </td>
   <td>
    Values taken from fileTypes.xml resource file.  Whitespace replaced with '_'
   </td>
   <td>
    wizardData
   </td>
  </tr>

  <tr>
   <td> 
    file upload
   </td>  
   <td> 
    fileType
   </td>
   <td> 
    <ul>
     <li>DATA</li>
     <li>POSITIONAL</li>
     <li>TEMPLATE</li>
    </ul>
   </td>
   <td> 
    Derived from input field(s) selected
   </td>
   <td>
    UploadedFileCmd
   </td>
   <td>
    Values taken from UploadedFile.FileType enum
   </td>
   <td>
    uploadedFiles
   </td>
  </tr>


  <tr>
   <td> 
    file upload
   </td>  
   <td> 
    fileName
   </td>
   <td> 
    <ul>
     <li>*.csv</li>
     <li>*.xls</li>
     <li>*.xlsx</li>
     <li>rosetta.template</li>
    </ul>
   </td>
   <td> 
    Derived from uploaded CommonsMultipartFile
   </td>
   <td>
    UploadedFileCmd
   </td>
   <td>
   </td>
   <td>
    uploadedFiles
   </td>
  </tr>



 </tbody>
</table>