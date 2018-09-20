* Welcome to the Unix-and-Shell-Programming-16CS33- wiki!
##  command :loginctl

Description

It may be used to introspect and control the state of the **systemd**(1) login manager system-logind.service(8)

 ![login](https://user-images.githubusercontent.com/43108647/45806786-8a5ed600-bcdf-11e8-9b9b-5a5d1ec13995.png)

## command option:

## 1.loginctl -a

Description

When Showing session/user/seat properties,show all properties regardless of whether they are set or not.

![a](https://user-images.githubusercontent.com/43108647/45813525-825b6200-bcf0-11e8-8313-0bc9293e4fd8.png)

## 2.loginctl -p

Description

When showing session/user/seat properties,limit display to certain properties as specified as argument.if not specified,all set properties are shown.the argument should be a property name,such as "sessions".if specified more than once,all properties with the specified names are shown.
      