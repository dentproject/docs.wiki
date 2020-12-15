#            DENT TSC 10/21/2020


<table>
  <tr>
   <td><strong>Member Company</strong>
   </td>
   <td><strong>TSC Voting </strong>
   </td>
   <td><strong>Proxy/Alternate</strong>
   </td>
   <td><strong>Attendance</strong>
   </td>
  </tr>
  <tr>
   <td>Amazon 
   </td>
   <td>Steve Noble (chair)
   </td>
   <td>Sandeep Nagaraja
   </td>
   <td> x
   </td>
  </tr>
  <tr>
   <td>Cumulus
   </td>
   <td>Roopa Prahbu
   </td>
   <td>Andy Roulin
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>Delta Worldwide
   </td>
   <td>Leander Chang
   </td>
   <td>Clement Chang
   </td>
   <td> x
   </td>
  </tr>
  <tr>
   <td>Marvell
   </td>
   <td>Moti Nisim
   </td>
   <td>Yaron & Mickey Rachamim<strong> </strong>
   </td>
   <td> x
   </td>
  </tr>
  <tr>
   <td>Mellanox 
   </td>
   <td>Sagi Rotem
   </td>
   <td>Moni Levy
   </td>
   <td> x
   </td>
  </tr>
  <tr>
   <td>EdgeCore
   </td>
   <td>Deming Liu
   </td>
   <td>Even Wang
   </td>
   <td> x
   </td>
  </tr>
  <tr>
   <td>Wistron
   </td>
   <td>Alan Yen
   </td>
   <td>Will Chao
   </td>
   <td> x
   </td>
  </tr>
</table>


- Approve Previous minutes

- Today's Agenda

- Standing Agenda Items

     - Sysfs/ONLP Updates

     - Request proposals from TSC on peripheral management (SFP Management, etc)

 - Setup Github Wiki / Project Dent Repos / Document Code Submission Guidelines 

 - Platform Tests

     - 	Framework is moving along well

- dentOS v2 Features List



*   See previous meetings

- New Feature Requests



*   POE Controller
    *   Part 1 -  The hardware specific initialization that is unique per switch. This allows hardware negotiation based on the POE classes to work safely, but doesn’t provide any software control. It includes things like making sure the power supply limits and front panel mappings are configured in the POE controller. 
    *   Part 2 - The software that allows you to have more precise control and monitoring of POE. This allows for power reservations separate from and more precise than the POE classes, monitoring power draw, etc..

- New Agenda Items



*   Jenkins is setup at LF
*   Marvell switchdev code does not merge with current dentOS main branch
    *   Marvell will add latest code and rebase off of current dentOS
*   Removing non-supported systems - agreed
*   Are any DENT hardware systems being contributes to OCP
*   Open dentOS github repository
    *   Code - No agreement at this time
    *   HCL - Can be on the dent.dev site
    *   Wiki - Everyone agrees Yes
    *   Meeting Notes
*   Naming convention
    *   Based on Hitchhikers Guide
        *   #1 Arthur

- Any Other Items

      -    Marvell Code Reviews

- Meeting Summary



*   