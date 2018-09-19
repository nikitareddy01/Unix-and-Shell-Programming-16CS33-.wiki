![](a.png)![](a.png)# * Welcome to the Unix-and-Shell-Programming-16CS33- wiki!
##  command :loginctl
[](login.png)
Description

It may be used to introspect and control the state of the **systemd**(1) login manager system-logind.service(8)
 
## command option:
## 1.loginctl -a

Description

When Showing session/user/seat properties,show all properties regardless of whether they are set or not.
## 2.loginctl -p

Description

When showing session/user/seat properties,limit display to certain properties as specified as argument.if not specified,all set properties are shown.the argument should be a property name,such as "sessions".if specified more than once,all properties with the specified names are shown.
      