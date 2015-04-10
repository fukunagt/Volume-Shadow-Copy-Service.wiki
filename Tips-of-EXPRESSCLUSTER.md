## Check on which server a failover group or a resource is running
From EXPRESSCLUSTER X 3.0, **-n** option is available for **clpgrp** and **clprsc** command. If you type **clpgrp -n \<failover group name\>** or **clprsc -n \<resource name\>**, you can get **the server name** that runs the failover group or the resource.

```bat
C:\> clpgrp -n failover
server1
```

```bat
C:\> clprsc -n fip
server1
```

If the failover group or the resource is not running, NULL will be returned.

```bat
C:\> clprsc -n fip
  

```

And I have uploaded some sample script to check if a failover group or resource is running on localhost. If you have any question, please let me know. 

https://github.com/fukunagt/EXRESSCLUSTER/blob/master/script/checkgrpsrv.bat
https://github.com/fukunagt/EXRESSCLUSTER/blob/master/script/checkrscsrv.bat