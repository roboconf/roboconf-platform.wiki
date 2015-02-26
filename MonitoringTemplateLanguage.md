# Monitoring Template Language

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
of every Roboconf model data (```Application```, ```Component```, ```Instance```
…). Those data may be presented to multiple monitoring tools, that accept
various input formats. Thus, the template language must provide a universal and
extensible way to format data.

Formatted data are periodically written to files by the roboconf Deployment
Manager (DM). The operators/monitoring tools are then able to read those files,
using their native input format, and to act accordingly.

<center>
![Roboconf monitoring overview][overview]<br/>
**Roboconf monitoring overview**
</center>

## Application monitoring

…

## Template language reference

…

[overview]: figures/MonitoringOverview.jpg?raw=true "Roboconf monitoring overview"
