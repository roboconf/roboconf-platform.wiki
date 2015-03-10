# Monitoring Template Language

**Roboconf Specification Request**: [232][issue 232]

**Status**: *Working Draft* (2015-03-03)

**Editors**:
  - [Pierre Bourret][bourretp], Université Joseph Fourier
  - [Vincent Zurczak][vincent-zurczak], Linagora

[**Revisions**][history]

--------------------------------------------------------------------------------

```
WARNING:
This specification is a DRAFT: a work in progress that is intended to be
published, which may or may not be ready for adoption. It should not
necessarily be considered factual or authoritative.
```

## Introduction

This page proposes a template notation to generate Roboconf monitoring files.
This language is needed to provide the Roboconf monitoring support feature, as
requested by [issue 155][issue 155].


## Context

While Roboconf can manage the deployment of applications on various cloud
infrastructures, the physical and virtual machines that are part of the
application still need to be monitored. This monitoring task is very specific
to the actual infrastructure, and operators need to collect numerous data
from the physical and virtual machines, components, instances and services
deployed by Roboconf.

However operative maintenance is very touchy: operators use dedicated
monitoring tools (e.g. Nagios, Shinken, Cacti …). They do not want to be
distracted by (yet) another tool that messes up their carefully written
configuration files with generated and unpredictable content. Instead of
intruding the operator's universe, Roboconf must provide a simple and universal
way to present relevant data to the monitoring tools. Operators are then free to
extract the data they want, whenever they want.

The proposed *Roboconf Monitoring Template Language* must allow the extraction
of every Roboconf model data (`Application`, `Component`, `Instance` …). Those
data may be presented to multiple monitoring tools, that accept various input
formats. Thus, the template language must provide a universal and extensible way
to format data.

Formatted data are periodically written to files by the Roboconf Deployment
Manager (DM). The operators/monitoring tools are then able to read those files,
and/translate then into their native input format, and to act accordingly.
So output files might be written into the monitoring native syntax, but most of
the time, as more tool-specific information is needed, there are written as a
pivot easy-to-parse intermediate file.

<center>
![Roboconf monitoring overview][overview]<br/>
**Roboconf monitoring overview**
</center>


## Application monitoring

The monitoring of Roboconf applications can be configured during its execution.
It is extended, at runtime, with new monitoring templates. The Deployment
Manager register those templates in the application configuration directory
(where application resources are extracted and stored).

<center>
![Runtime application monitoring][appMonitoring]<br/>
**Runtime application monitoring**
</center>


### Generated files

When an application is configured to produce monitoring files, the DM generates
and updates files in the application configuration directory. For instance an
application named `MyApp` will have its generated monitoring files located in
the `monitoring-generated/MyApp/` directory. If the application configuration
directory is `/tmp` (the default), then the generated monitoring files of this
same application will be located in `/tmp/monitoring-generated/MyApp/`.

Each template file generates one output monitoring file. The exact name of the
output file depends upon the name of the template file, which **must** end with
a `.tpl` extension. For instance, a template file named `nagios.conf.tpl` will
generate a file named `nagios.conf`:

```
monitoring-template/
   |- MyApp/
     |- nagios.conf.tpl
     |- config.json.tpl
     |- config.properties.tpl
monitoring-generated/
   |- MyApp/
     |- nagios.conf
     |- config.json
     |- config.properties
```


## Template language overview

The Roboconf Monitoring Template Language must allow to address all the possible
configuration input formats of various monitoring tools. It must not be tight
to a specific configuration syntax. Quite the opposite: the template language
must be universal and extensible, in order to cover changes in the monitoring
tools configuration syntax, or to be able to feed newcomers.

The main concept is that a template file (TPL) is written in the target syntax,
and contains special instructions, recognized by the template engine. These
instructions will be substituted by some Roboconf application monitoring data
(e.g. IP address, hostname …).

The Roboconf Monitoring Template Language relies on two things:
  - a hairy *à la mode* template engine, [*{{ mustache }}*][mustache], which is
used to define the layout of the generated monitoring files.
  - a monitoring data structure that can represent all the various Roboconf
model entities (`Application`, `Component`, `Instance`…). Those structured data
feed the template with Roboconf objects (instance name, path & status, exported
configuration properties…), so they can be written down in the generated
monitoring output file.


### The {{ mustache }} template engine.

The Roboconf monitoring engine reads templates written using the
[mustache][mustache] syntax. It allows to generate files in various output
formats, e.g. JSON, properties…

Here is a quick example of a template that, for each root instance of the
application, outputs its path, status and IP address:

```
{
  "rootInstances": [
    {{#rootInstance}}
    {
      "path":   "{{path}},
      "status": "{{status}}",
      "ip":     "{{ip}}"
    },
    {{/rootInstance}}
  ]
}
```

For instance, when applied to the Roboconf "Getting Started Tutorial"
application, this template could produce the following output:

```json
{
  "rootInstances": [
    {
      "path":   "/Apache VM",
      "status": "DEPLOYED_STARTED",
      "ip":     "192.168.0.12"
    },
    {
      "path":   "/Tomcat VM 1",
      "status": "DEPLOYED_STARTED",
      "ip":     "192.168.0.29"
    },
    {
      "path":   "/Tomcat VM 2",
      "status": "DEPLOYED_STARTED",
      "ip":     "192.168.0.30"
    },
    {
      "path":   "/MySQL VM",
      "status": "DEPLOYED_STARTED",
      "ip":     "192.168.0.57"
    },
  ]
}
```

This section does not intend to provide a complete description of the mustache
template engine syntax, but rather to show how it can actually be used to
generate monitoring files for Roboconf applications. The
[mustache manual][mustache manual] details more precisely all the syntactic
constructions you can use in your templates. You may also have a look at the
documentation of the Java implementation of the mustache engine,
[Mustache.java][Mustache.java], which is internally used by the Roboconf
monitoring support engine.

The following section details the underlying monitoring model: which mustache
tags are defined, and how you can refer to them.


### Roboconf Monitoring Data Model

*Coming soon…*



[issue 232]: https://github.com/roboconf/roboconf-platform/issues/232 "Specification for the monitoring support & template"
[bourretp]: https://github.com/bourretp "Pierre Bourret"
[vincent-zurczak]: https://github.com/vincent-zurczak "Vincent Zurczak"
[history]: https://github.com/roboconf/roboconf-platform/wiki/Monitoring-Template-Language/_history "Specification history"
[issue 155]: https://github.com/roboconf/roboconf-platform/issues/155 "Add Monitoring Support"
[overview]: figures/MonitoringOverview.jpg?raw=true "Roboconf monitoring overview"
[appMonitoring]: figures/ApplicationMonitoring.jpg?raw=true "Runtime application monitoring"
[mustache]: https://mustache.github.io/ "{{ mustache }}"
[mustache manual]: https://mustache.github.io/mustache.5.html "Mustache Manual"
[Mustache.java]: https://github.com/spullara/mustache.java "Implementation of mustache.js for Java"
