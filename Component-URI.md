## Component

In YADT components are:
* artefacts
* hosts
* services

Components are **always host specific**.

## Dependencies

Components may require components, for example: a webapplication (a service in YADT) requires a tomcat web application server (a service in YADT).

## Syntax
To address components YADT uses component URIs.
Possible schemes in component URIs are: artefact, host, and service.

```
{artefact|host|service}://<hostname>[/<name>[/<version>]]
```