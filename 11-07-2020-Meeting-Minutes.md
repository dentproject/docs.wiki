#            DENT TSC 10/7/2020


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
   <td> 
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



*   

- New Agenda Items



*   

- Any Other Items

      -    Marvell Code Reviews

- Meeting Summary



*   Mellanox prefers code to be reviewed in the kernel first before it is backported to dentOS.
*   Moni has created a wiki page for the dentOS project.
*   Need to update v2/v3 feature list
*   Feature List v2:
    *   VxLAN - Needs Marvell SwitchDev support
    *   IPv6 - 
    *   NAT - Needs SwitchDev support
        *   Static/Dynamic
    *   OSPF / ISIS?
    *   NetConf/OpenConfig - In FRR
    *   PPPoE
    *   EVPN Multihoming (Coming in  FRR 7.x)
        *   Anycast Gateway
    *   801.x
    *   Devlink
*   Features List v3
    *   MCLag - Need to study if there are any open versions
    *   802.1br
    *   Port Security
*   Vote on merging Marvell code
    *   No objection.
*   Release name?