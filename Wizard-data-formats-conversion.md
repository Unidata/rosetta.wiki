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
    User Input 
   </td>
   <td> 
    Values taken from platforms.xml resource file.  Whitespace replaced '_'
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
    User Input (derived if platform is the input)
   </td>
   <td>
    Values taken from cfTypes.xml resource file.  Whitespace replaced '_'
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
    Derived from platform
   </td>
   <td>
    Values taken from platforms.xml resource file.  
   </td>
  </tr>
 </tbody>
</table>