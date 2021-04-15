zdtpdsu is nothing more than a "wrapper" for pdsUtil. The nice thing is you can extract, edit and overlay with just one command. Using the normal zPDT utility (pdsUtil) requires you first extract a PDS member from z/OS disk volume, edit the resulting text file, then run pdsUtil again to overlay the file back to the z/OS disk.  With zdtpdsu all this can happen with one command! 

zdtpdsu accepts six parameters 
  -d Volume Directory           Optional: will default to current directory

  -v Volume Name                Required: Volume containing the PDS to be updated

  -p PDS Name                   Required. PDS Name containing the Member to be updated

  -q Member Name                Required. Member Name to be updated

  -r Search String              Required. Search String to be replaced by Replacement String

  -x Replacement String         Required. Replacement string which will replace Search String




To update a pds Member to change string ABC with XYZ then you could run the following command:

zdtpdsu -d /home/ibmsys1/zdt/volumes -v C4CFG1 -p ADCD.Z24C.PARMLIB -m MEMBER1 -r ABC -x XYZ

Notes:
- Both Search String and Replacement String are case sensitive. In example above, if the member contains string abc (instead of ABC) then no replacement will be made.

- All lines containing the Search String will be affected. So anywhere in the PDS Member where string ABC is found, it will be replaced with XYZ. 

- If you are replacing complex strings that contain special characters it is best to enclose the string in quotes, for example:
zdtpdsu -d /home/ibmsys1/zdt/volumes -v C4CFG1 -p ADCD.Z24C.PARMLIB -m MEMBER1 -r "172.26.1.2" -x "10.1.1.2"

- If you leave off the Replacement String (-x) then you can "test" what lines will match your search string as no replacements will be made if there is no -x specification. 

- This utility creates a backup of the member being changed in /tmp/memName_original

