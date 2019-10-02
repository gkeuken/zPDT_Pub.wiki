Details on zdtVcreate:

Execute zdtVcreate without any arguments or with --help to obtain information on required inputs.

Typically to create new zPDT volumes you must run the alcckd command in the linux host, then attach the new file to the emulator, run ICKDSF initialization for the new volume on z/OS and vary it online. The main purpose/benefit and reason for creating this utility is to eliminate the need to run the ICKDSF initialization on z/OS. The benefit being you can create new zPDT emulated disks and use them right away! I think it's cool. 

zdtVcreate will allow you to create the following 3390 Mod types:
1, 3, 9, 27, 54

So how do I avoid z/OS ICKDSF initialization you ask? Well .. read on my friend.

zdtVcreate performs the following:

- Allocates a zPDT Linux Disk File using the zPDT command alcckd  
- Copies (prepends) a "pre-formatted/initizlied" file which I call a "stub" into the file created by alcckd.
- Edits the resulting file to update required offsets with appropriate sizing 
- Edits the resulting file to update VTOC naming based on volume name chosen by user
- Optionally updates the volume file to enable it to be SMS managed
- Optionally mounts the new volume to zPDT, via awsmount, assuming user has available devices to do so
- Optionally Varies drive online to z/OS
- Optionally runs ICKDSF REFVTOC

Since the "stub" file used (mentioned above in 2nd point) is based off a 3390 Mod 1, and the utility allows you to define up to a Mod 54, there is some offsets in the Disk file that are adjusted based on the sizing of the volume the user desires. The other issue is that in order for z/OS to realize the new volume size we need to run ICKDSF REFVTOC on the device (when it's online to z/OS).

The interface to z/OS is via zPDT command oprmsg.
ICKDSF REFTOC JCL is submitted to z/OS via Jes2 "hot" reader. This is a device 00c configured via awsrdr in the zPDT Devmap file. JES2 must also have a RDR defined:
for example:
RDR(1) DEVICE=00C

As I wrote this utility for ADCD and zD&T I have this preconfigured in the z/OS system.

