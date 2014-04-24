# Metatargets, Dependencies and Readonly Services

This section describes the use of metatargets and readonly services.

## Metatargets

The term _Metatargets_ refers to the inclusion of [targets](https://github.com/yadt/yadtshell/wiki/Target) from within other targets. Under certain circumstances, for example when creating constructs from many interdependent target files, you may end up not [specifying all the dependencies](https://github.com/yadt/yadtshell/wiki/Host-Configuration) of a service or host in your target files. In this case any services that have unresolved targets automatically become _Readonly Services_.

## Readonly Services

Readonly services are special, because they can not be controlled -- in the sense of a state change -- from YADT. Instead you may only query and display their current status.

## Example