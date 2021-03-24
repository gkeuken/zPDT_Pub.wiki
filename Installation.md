How to Install.

Clone this repo!

Execute either zdtVcreate, zdtVresize, zdtmsg or stopZos using the Linux user that you would use to run any other zPDT command. You likely will want to add the location of the commands to your PATH. It's best to execute the commands from within the directory where the z/OS disk volume files reside.

Run any of the commands without arguments to see help or add the --help parameter.

By default, automated processing is utilized and when doing volume Resize, you must provide the Password during script execution so that the JCL submission can pass thru to Jes2 and be authorized. The default User for this is IBMUSER, however, you can override this using the -u argument.

The directory in linux that the JES2 reader is "listening" on is specified in the DEVMAP file with the awsrdr stanza. The default location is /home/ibmsys1/zdt/cards .. you can override using the -j argument.