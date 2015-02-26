# Monitoring Template Language

```
WARNING:
This is specification is a DRAFT: a work in progress that is intended to be
published, which may or may not be ready for adoption. It should not necessarily
be considered factual or authoritative.
```

This page propose a new language called *Roboconf Monitoring Template Language*
(RMTL). This language is needed to provide the Roboconf monitoring support
feature (issue roboconf/roboconf-platform#155).


## Context

While Roboconf can manage the deployment of applications on various cloud
infrastructures, the physical and virtual machines that are part of the
application still need to be monitored. This monitoring task is very specific
to the actual infrastructure, and operators need to collect numerous date
from the physical and virtual machines, components, instances and services
deployed by Roboconf.

However operative maintenance is very touchy: operators use dedicated
monitoring tools (e.g. Nagios, Shinken, Cacti …). They do not want to be
distracted by (yet) another tool that messes up their carefully written
configuration files with generated & unpredictable content. Instead of intruding
the operator's universe, Roboconf must provide a simple and universal way to
present relevant data to the monitoring tools. Operators are then free to
extract the data they want, whenever they want.

The proposed *Roboconf Monitoring Template Language* must allow the extraction
of every Roboconf model data (`Application`, `Component`, `Instance` …). Those
data may be presented to multiple monitoring tools, that accept various input
formats. Thus, the template language must provide a universal and extensible way
to format data.

Formatted data are periodically written to files by the Roboconf Deployment
Manager (DM). The operators/monitoring tools are then able to read those files,
using their native input format, and to act accordingly.

<center>
![Roboconf monitoring overview][overview]<br/>
**Roboconf monitoring overview**
</center>


## Application monitoring

The monitoring of Roboconf applications can be configured in two ways:
  - The application package can embed one or several monitoring templates,
located in the `/monitoring` archive directory.
  - The application can be, at runtime, extended with new monitoring templates.
In this case, the Deployment Manager add those templates in the application
configuration directory (where application resources are extracted and stored).

<center>
![Embedded *vs.* Runtime application monitoring][appMonitoring]<br/>
**Embedded *vs.* Runtime application monitoring**
</center>

Those two ways to monitor an application are not mutually exclusive, and it is
possible to extend an existing monitoring configuration at runtime with
additional/updated templates.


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

### Instructions
All the template instructions starts with a dollar sign `$`, immediately
followed by an opening curly brace `{`. Then the content of the instruction
follows, terminated by a closing curly brace `}`. This syntax is directly
inspired from the *Apache Ant* variable substitution syntax.

For instance, the following template contains multiple instructions.

```
{
  "host_name":   "${hostname}",
  "address":     "${ip}",
  "uptime":      "${uptime}"
}
```

Once processed by the template engine, the result could looks like this:
```json
{
  "host_name":   "Apache",
  "address":     "192.168.0.10",
  "uptime":      "08:16:32 up  6:38,  3 users,  load average: 0,34, 0,43, 0,49"
}
```

### Escaping

…

Of course the target configuration syntax may use dollar signs and curly braces.
This is why it is possible to escape those characters, so they are not
interpreted as instructions by the template engine. The escape character is the
anti-slash `\`.

Knowing when to escape a character is quite simple, and determined by the
following rules, sorted by descending priority:
  - Any anti-slash character `\` that is not part of an escape sequence must
be escaped: `\\`. For instance `C:\Windows\System32` becomes
`C:\\Windows\\System32`
  - …

## Template language reference

…

[overview]: figures/MonitoringOverview.jpg?raw=true "Roboconf monitoring overview"
[appMonitoring]: figures/ApplicationMonitoring.jpg?raw=true "Embedded vs. Runtime application monitoring"
