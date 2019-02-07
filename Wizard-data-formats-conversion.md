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
    Comments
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
    Values taken from platforms.xml resource file.  Whitespace replaced with '_'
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
    Values taken from cfTypes.xml resource file.  Whitespace replaced with '_'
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
    Values taken from platforms.xml resource file.  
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
    Values taken from metadataProfiles.xml resource file.  
   </td>
  </tr>
 </tbody>
</table>