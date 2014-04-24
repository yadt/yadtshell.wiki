# Metatargets, Dependencies and Readonly Services

This section describes the use of metatargets and readonly services.

## Metatargets

The term _Metatargets_ refers to the inclusion of [targets](https://github.com/yadt/yadtshell/wiki/Target) from within other targets. Under certain circumstances, for example when creating constructs from many interdependent target files, you may end up not [specifying all the dependencies](https://github.com/yadt/yadtshell/wiki/Host-Configuration) of a service or host in your target files. In this case any services that have unresolved targets automatically become _Readonly Services_.

## Readonly Services

Readonly services are special, because they can not be controlled -- in the sense of a state change -- from YADT. Instead you may only query and display their current status.

## Example

Consider the following directory structure:

```
.
├── application
│   └── target
└── frontend
    └── target
```

The file `frontend/target` initially looks like:

```yaml
hosts:
    frontend.example.com
```

And the `frontend` machine contains the following configuration:

```yaml
services:
    httpd:
        is_frontservice: true
        needs_services: ["service://application.example.com/tomcat"]
```

In this case the tomcat service is located on the remote machine `application` and since the target file contains only the host `frontend` the `tomcat` target is now readonly.


Now let's assume the tomcat service is configured and there is an additional target file which includes this host:

```yaml
hosts:
    application.example.com
```

You can then use the metatargets feature to include this target:

```yaml
hosts:
    fronted.example.com
includes:
    application
```

In this case, the tomcat service will not be readonly.