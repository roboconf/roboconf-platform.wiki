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
This is specification is a DRAFT: a work in progress that is intended to be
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

### Instructions

All the template instructions start with a dollar sign `$`, immediately
followed by an opening curly brace `{`. Then the content of the instruction
follows, terminated by a closing curly brace `}`. This syntax is directly
inspired from the *Apache Ant* variable substitution syntax.

For instance, the following template contains three distinct instructions:

```
{
  "name":          "${name}",
  "address":       "${ip}",
  "port":          "${port}"
}
```

Once processed by the template engine, the result could look like this:

```json
{
  "name":          "Apache",
  "address":       "192.168.0.10",
  "port":          "8080"
}
```

An instruction is thus structured as shown below:

```
  ${instruction}
```

It is composed of:

  - an **instruction start**: `${`, a dollar sign `$`, immediately
followed by an opening curly brace `{`.
  - an **instruction content**: an arbitrary string contained between the
previous element and the next one (in the above example: `instruction` is the
content)
  - an **instruction stop**: `}`, the closing curly brace character.

Everything that is *outside* of an instruction will be kept untouched, and
written as is to the output file. On the contrary, the content of an instruction
will be interpreted by the Roboconf template engine. The result is then
substituted to the entire instruction, as shown in the above example.


### Escaping

The instruction syntax defined in the previous section may interfere in the
target configuration syntax, which may also use dollar signs and curly braces.
It is thus possible to escape certain sequences, using the **escape character**
`\` (anti-slash), so they are not interpreted as instructions:

  - an instruction start `${` can be escaped if it must not be interpreted. For
instance, if you want `${[(_~ ASCII ART ~_)]}$`, you must write
`\${[(_~ ASCII ART ~_)]}$`.
Isolated `$` and `{` characters do not need to be escaped, as long as they are
not nearby, in this particular order. For instance `$ 23.99` and `;-{` do *not*
need to be escaped.
  - The `\` escape character itself only needs to be escaped if it appears just
before an instruction start `${` that must not be escaped. For instance:
`C:\Document and Settings\${user}` becomes `C:\Document and Settings\\${user}`.
  - Other situations are non-ambiguous, and thus do not need special treatment.
For instance the following lines does *not* escape anything; they are not
considered as plain text without instructions.

```
int main() { }
C:\Currency\$\US\
logger.info("Hello {}!\nYou have {} new mails", $name, $mail.length);
```

Note that those escape rules only apply *outside* instructions. Indeed, the
syntax of instructions may require escaping too. The instruction reference
details, for each instruction, on which case they need to be escaped, and how.


## Template language instruction reference

This section details the different instructions that can be used inside a
template file.

*General syntax* | *Description*
---------------|------------
`${/instance/path}`<br/><br/>*Examples*:<ul><li>`${/Apache VM/Apache}`</li><li>`${/Tomcat VM/Tomcat/myapp.war}`</li></ul> | **Instance reference**<br/>Selects a particular instance of the application. The path *must* be absolute (.i.e. starts with a leading slash `/` character). By default this instruction outputs the path of the selected instance, or the empty string if no instance with the specified path exists. However this instruction is rarely used alone, but rather composed with other instructions (see below).<br/><br/>*Instance path escaping*:<br/>It may happen that an instance path contains instruction characters such as `/`, `#` or `$`. In such cases, those characters must be escaped: `\/`, `\#`, `\$`.
`${/instance/path#var}`<br/><br/>*Examples*:<ul><li>`${/Apache VM/Apache#port}`</li><li>`${/Apache VM#ip}`</li> | **Exported variable reference**<br/>Selects the value of the variable exported by a particular instance of the application.<br/>If no variable with the specified name is exported by the instance, this instruction produces an empty string.
`${$VAR}`<br/><br/>*Examples*:<ul><li>`${$HOME}`</li><li>`${$JAVA_HOME}`</li> | **Environment variable reference**<br/>Outputs the content of a DM environment variable. If no variable with such a name is defined, this instruction produces an empty string. Note that whatever the underlying OS is, the syntax remains the same (no Windows-style `%VAR%`)


## Complete example

Consider the classic Roboconf tutorial application: a frontal Apache server and
two Tomcats using a MySQL database.


### List VMs and IPs

We would like to generate a monitoring properties file that lists the VMs their
IP address. For instance:

```ini
tomcat.vm1.ip=192.168.1.18
tomcat.vm2.ip=192.168.1.11
```

… can be generated with the following template:

```
tomcat.vm1.ip=${/Tomcat VM 1/Tomcat#ip}
tomcat.vm2.ip=${/Tomcat VM 2/Tomcat#ip}
```


### Going further

With the same example, we now would like to generate something more detailed,
using JSON syntax, with the ports of the different servers.

```json
"MySQL": {
  "ip": "192.168.1.63",
  "port": 3306
},

"Tomcat 1": {
  "ip": "192.168.1.18",
  "portAJP": 8009
},

"Tomcat 2": {
  "ip": "192.168.1.11",
  "portAJP": 8009
}
```

This could be done with the following template:

```
"MySQL": {
  "ip": "${/Mysql VM/Mysql#ip}",
  "port":${/Mysql VM/Mysql#port}
},

"Tomcat 1": {
  "ip": "${/Tomcat VM 1/Tomcat#ip}",
  "portAJP": ${/Tomcat VM 1/Tomcat#portAJP}
},

"Tomcat 2": {
  "ip": "${/Tomcat VM 2/Tomcat#ip}",
  "portAJP": ${/Tomcat VM 2/Tomcat#portAJP}
}
```



[issue 232]: https://github.com/roboconf/roboconf-platform/issues/232 "Specification for the monitoring support & template"
[bourretp]: https://github.com/bourretp "Pierre Bourret"
[vincent-zurczak]: https://github.com/vincent-zurczak "Vincent Zurczak"
[history]: https://github.com/roboconf/roboconf-platform/wiki/MonitoringTemplateLanguage/_history "Specification history"
[issue 155]: https://github.com/roboconf/roboconf-platform/issues/155 "Add Monitoring Support"
[overview]: figures/MonitoringOverview.jpg?raw=true "Roboconf monitoring overview"
[appMonitoring]: figures/ApplicationMonitoring.jpg?raw=true "Runtime application monitoring"
