# Welcome to the SCDRM wiki!


## What is SCDRM?
It is a wrapper that acts as Ansible local agent and disaster recovery daemon for enterprise environments currently only for Red Hat Enterprise Linux.

Software stack:
 - AIDE: Intrusion detection system
 - Ansible: provided as Ansible roles/collection, intended as Ansible local agent
 - Git: change tracking and reverting
 - script/tlog: terminal session logging

It enforces secure change process, does security reporting, change tracking and management. 

Can coexist with existing change management systems like Puppet, CFEngine, Ansible...

***

## Why would someone run it?
Because people make mistakes!

Because managing N(N)k machines in a heavily segmented infrastructure with Ansible is fun and easy!



### Answer this question! 


If a junior sysadmin makes a typo in a playbook which got executed on ENTIRE inventory, and the typo resulted in /etc/passwd file getting deleted/overwritten, how long would it take you to recover from this?

How bad would it hurt?


***
## How to use it?
Get the project from Github or Ansible Galaxy.

Install and adjust settings to your needs - change configuration variables, update .gitignore and aide.conf.

By default your systems are actively set for disaster recovery, few most common scenarios.

Spin it up from 'dryrun' mode to active system critical configuration protection.

Embrace new change process into your environment by starting using 'adminmode/adminstart(-auto)' for all and any system changes, both interactive and automated.

Get daily reports and make unauthorized changes impossible.


***
## Targeted audience
Anyone looking for a free Ansible local agent.

Anyone interested in running a free local disaster recovery agent for RHEL and up the uptime.

Enterprise environments requiring hard and heavy security posture and compliance.

Security managers looking for a free compliance/reporting/audit tool.


***
## What does it do / how does it work
By default it will check for few most common man made disaster scenarios, like stopped network/SSH, missing default route, bad permissions, etc. When found it will revert to defaults, i.e. restart network/SSH or restore previously known default route.

When set with 'dryrun=0' it will actively protect /etc, /usr/lib/systemd/ and /usr/lib64/security, by using local Git instance for every directory. It uses Git to revert any unauthorized change.

It will record terminal user session for debugging/accounting purposes.

All changes are committed with local Git instances and AIDE update is ran after EVERY exit from 'adminmode'.

A global Git instance is taking care of commit metadata for every machine in your inventory, so the management node should always know about the current state in the infrastructure.
This makes possible to revert settings for entire infrastructure in a safe and automated manner or just hunt for any unauthorized changes.

Adminmode allows ONLY ONE user/script/playbook at a time to be doing changes to a machine. No more stepping over toes.

***
## LICENCE
GNU GPL v3 - see LICENSE for more details.


## VIDEO DEMO - v1.4.7
You can watch the demo at:

https://ibm.webex.com/ibm/ldr.php?RCID=370447dfd337cc651036af46684c0ae1

Enter with iPNngwP8
