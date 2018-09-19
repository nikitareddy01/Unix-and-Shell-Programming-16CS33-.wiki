# * Welcome to the Unix-and-Shell-Programming-16CS33- wiki!
##  command :loginctl

Description

It may be used to introspect and control the state of the **systemd**(1) login manager system-logind.service(8)
 
## command option:
## 1.loginctl -a

Description

When Showing session/user/seat properties,show all properties regardless of whether they are set or not.
![screenshot 13](https://user-images.githubusercontent.com/43108647/45732999-73938300-bbfc-11e8-835d-72ec69a1d7e8.png)
## 2.loginctl -p

Description

When showing session/user/seat properties,limit display to certain properties as specified as argument.if not specified,all set properties are shown.the argument should be a property name,such as "sessions".if specified more than once,all properties with the specified names are shown.
      