* Welcome to the Unix-and-Shell-Programming-16CS33- wiki!
##  command :loginctl

Description

It may be used to introspect and control the state of the **systemd**(1) login manager system-logind.service(8)


![login](https://user-images.githubusercontent.com/43108647/45821732-91014380-bd07-11e8-83ec-b2eb4580ed00.png)

 
## command option:

## 1.loginctl -a

Description

When Showing session/user/seat properties,show all properties regardless of whether they are set or not.

![a](https://user-images.githubusercontent.com/43108647/45822420-0f121a00-bd09-11e8-8db1-7281c9bfe09e.png)



## 2.loginctl -p

Description

When showing session/user/seat properties,limit display to certain properties as specified as argument.if not specified,all set properties are shown.the argument should be a property name,such as "sessions".if specified more than once,all properties with the specified names are shown.

![p](https://user-images.githubusercontent.com/43108647/45822767-ce66d080-bd09-11e8-8d44-36ff80fc9bb7.png)

      