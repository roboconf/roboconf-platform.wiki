# Docker Support

**Roboconf Specification Request**: [242](../issues/242)

**Status**: *Working Draft* (2015-06-03)

**Editors**:
  - [Pierre-Yves Gibello](http://github.com/gibello), Linagora
  - [Vincent Zurczak](http://github.com/vincent-zurczak), Linagora

[**Revisions**](_history)

--------------------------------------------------------------------------------

```
WARNING:
This specification is a DRAFT: a work in progress that is intended to be
published, which may or may not be ready for adoption. It should not
necessarily be considered factual or authoritative.
```

# Use Cases

There are at least 3 use cases we can imagine with Docker.

## Simulation

Instead of deploying Software on a remote VM, we can use Docker locally to perform our deployment and make sure everything works. The Docker container acts as a VM, with a Roboconf agent inside.

## IaaS Creation

Assuming one has an existing server or machine (neither cloud-based nor virtualized), we could use Roboconf to manage remote Docker containers on this machine. Considering there could be one or many remote machines, we could use Docker to create some kind of IaaS based on Docker. In this scenario, a Docker container acts as a VM, with a Roboconf agent inside.

## Application Isolation

VMs have a big problem: there are generally too big for a single application. To prevent physical resources waisting, it is necessary to deploy several applications on a VM. However, this can be a problem in support and/or debug, since an application can eat system resources and impact other applications. For such a case, Docker could be a seen as a solution to guarantee isolation between applications. It would improve physical resources usage while preventing application cannibalism.

In such a scenarion, an application has to be run **alone** in its Docker container. The agent must be located outside (otherwise, we may consider it can alter the deployed application). Besides, the usual Roboconf life cycle is impacted. Deploy and start means create a new Docker container. Stop and undeploy means killing and deleting this container. The only thing to do is about updating the container whith new dependencies.