Welcome to the zPDT_Stuff wiki!

These utilities are run from the Linux host where zPDT emulation code is running.
These utilities are not fully compatible with emulated environments where z/OS is running as a guest in z/VM. In such environments you should use the -m option (for manual processing and take appropriate actions)

There are currently three Utilities included in this Repo:

1) [zdtVcreate](https://github.com/gkeuken/zPDT_Pub/wiki/zdtVcreate) -  Create a zPDT emulated Disk File for attaching to z/OS emulated systems, and automatically initialize & mount to z/OS. Supports both SMS and Non-SMS volume creation and standard sizes up to Mod 54.

2) [zdtVresize](https://github.com/gkeuken/zPDT_Pub/wiki/zdtVresize) - Enlarge an existing zPDT emulated Disk File, up to standard Mod 54 size.   

3) [zdtmsg](https://github.com/gkeuken/zPDT_Pub/wiki/zdtmsg) - send messages to z/OS console and get responses to your command. Great when you've logged off the User that started the emulator and oprmsg no longer gives you respones. 

The mod?stub files are binary. 

The zdtPyApi module contains several functions used by either/both of the above Utilites. It is not executed explicitly. 

These utilities should run in Python 2.7 and up. The -w argument in zdtmsg is only supported/functioning in Python 3.3 and up. You may need to create a symbolic link /usr/bin/python which points to the current version of python you are using, for example:
**ln -s /usr/bin/python3 /usr/bin/python**

[Installation](https://github.com/gkeuken/zPDT_Pub/wiki/Installation) - How to  
