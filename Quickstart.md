# Introduction

The [Cuckoo Project](https://cuckoosandbox.org/) is an automated malware analysis sandbox that
manages a number of virtual (or physical) hosts on which to run a suspicious file or open a
suspicious URL and extract from its behaviour a number of interesting metrics.

Due to a recent change in the project direction the main repository for active code development
is now hosted [here](https://github.com/spender-sandbox/cuckoo-modified), while the most
up to date documentation can be found [here](https://github.com/spender-sandbox/cuckoo-modified/tree/master/docs). This
latter documentation is more updated but requires to be compiled, so from time to time a good source of
information can be the [original manual](http://docs.cuckoosandbox.org/en/latest/) that sometimes differs
from the updated documentation. This guide is an effort in integrating these two sources of information.

# Components

The cuckoo sandbox is made up of a number of components, the main ones are:

- Cuckoo
- Cuckoo API server
- Cuckoo web interface
- VirtualBox

This guide will provide information on how to download, configure and run the required components.

# Assumptions

This guide assumes that the reader is familiar with [Debian](https://www.debian.org), preferably a recent version that,
at the time of writing, is names [Jessie](https://www.debian.org/releases/), is proficient with the
[Bash](https://www.gnu.org/software/bash/) shell, the standard list of UNIX administration tools and user/groups concepts and 
with some of the most common provisioning and management tools that will be used. 
All service management will be assumed to be [systemd](https://www.freedesktop.org/wiki/Software/systemd/) based
and the various steps will create systemd service files and use systemd logic.

The cuckoo software and almost all of its components are written in the [Python](www.python.org) language, with some using
the [Django](https://www.djangoproject.com/) or [Flask](http://flask.pocoo.org/) web frameworks so a minimal knowledge
of the tools around the language, mainly the `python` commands and the various `2` and `3` versions of it, will be useful.

Due to the nature of the analysis performed a Windows 7 host with a valid license is required and the host
must be configured to have [User Access Control](https://en.wikipedia.org/wiki/User_Account_Control) completely disabled. This documentation
has been written and tested only with Windows 7 and Windows 10.

# Host

The first step is configuration of the host that runs the cuckoo sandbox and all its components.

## Hardware support

There are no special hardware requirements for the main host, it is recommended to provide at least 8+ GB
ram as some will be used by cuckoo itself and a considerable part will be used by the virtual machine(s),
so scaling the memory requirements appropriately is necessary to avoid over committing problems (leading to
low or degraded performance).

It is recommended to run on a 64bit architecture - as is the standard at the time of writing and that
can be found in almost any consumer and enterprise grade physical system - even though a 32bit architecture
is expected to work with minimal or no tweaking. 

It is also recommended some sort of hardware virtualization support builtin in the CPU to optimize
performance, like AMD's [AMD-V](https://www.amd.com/es-xl/solutions/servers/virtualization) identified by the "svm"
cpuinfo flag or Intel's [VT-X](https://www-ssl.intel.com/content/www/us/en/virtualization/virtualization-technology/intel-virtualization-technology.html)
identified by the "vmx" cpuinfo flag.

## Operating System

The sandbox requires a recent Linux distribution with systemd support. [Debian](https://www.debian.org/) is recommended
as is the platform that has been used in writing and testing the current documentation, but any
reasonably recent systemd-based distribution should be compatible. Installation and basic configuration of the operating
system is not in the scope of this documentation but there are plenty of guides available in the public domain.

### Cuckoo specific OS configuration

#### Users

The creation of a separate user to run and manage all system software is recommended, this guide will assume that a
`cuckoo` user has been created on the system. On a Debian installation this user should be part of at least the following groups:

- cuckoo
- root
- sys
- adm
- disk
- lp
- man
- dialout
- voice
- cdrom
- tape
- sudo
- audio
- operator
- video
- plugdev
- staff
- users
- netdev
- messagebus
- input
- vboxusers

The last `vboxusers` is VirtualBox-specific, please refer to the appropriate chapter for configuration instructions, and different virtualization
solutions will most certainly require specific configuration.

#### Backports

In order to facilitate management and installation of the required software the `backports` repository is recommended
as the default software versions that ship with Debian tend to sometimes be a little behind the latest versions, sometimes
leading to difficulties in finding guides and documentation. To install the backports repository please refer to
the [official documentation](https://backports.debian.org/).

#### Useful packages

- [tmux](https://tmux.github.io/): a terminal multiplexer, facilitates administration of the system
- [git](https://git-scm.com/): a VCS that is the de-facto industry standard
- [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/): a Python tool manager that creates isolated and relocatable python
virtual environments
- build-essential: a meta-package that install a C compiler and related libraries and tools
- [haveged](http://www.issihosts.com/haveged/): an entropy daemon used to replenish the entropy of a system, especially useful when running on headless systems

### Kernel configuration

A recent Linux kernel is recommended, at the time of writing the `linux-image-4.7.0-1-amd64` package, together with its `linux-headers-4.7.0-1-amd64` header package
is the latest available.
# Cuckoo

This section details the requirements, installation and configuration of the main sandbox process.

## Requirements

### Python

Cuckoo runs on any reasonably recent version of python, this guide assumes Python version 2.7.9, the latest 2.x
available in Debian at time of writing. To check if python is already present on the host run

```
python --version
```

an answer similar to 

```
Python 2.7.9
```

will confirm Python is installed, while a `command not found` error will mean Python is missing.

To install Python and its development libraries (required later for installing the dependency libraries) 
you can run

```
apt-get install python python-dev
```

with root privileges.

### MongoDB

The main cuckoo component requires the [MongoDB](https://www.mongodb.com/) store to be available. This guide
will assume that the database is installed on the same host cuckoo runs on, to have the database separated just
replace the configuration, where relevant, with the required ip:port couple for the remote MongoDB server.

To install MongoDB server, client tools and development libraries (required later to install the Python client
libraries) on a Debian host simply run

```
apt-get install mongodb-server mongodb-clients mongodb-dev
```

This should provide a reasonably recent version of MongoDB, as found in the Debian repositories. If no such version
is available or if the version is too old, you can follow the instructions at [this page](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/)
for the latest instructions on obtaining and installing from the repositories provided by the MongoDB organization.

## Installation

Installing cuckoo requires a number of python of python dependencies. The fastest and most convenient way to
install all of them is to use a virtualenv and a service file using that particular python executable.

To install cuckoo, the guide will assume that the main root will reside in `/opt/cuckoo` simply clone the main repository with

```
git clone https://github.com/spender-sandbox/cuckoo-modified /opt/cuckoo
```

The next step is to create the virtualenv to hold all the python dependencies. To do so, assuming the virtualenv directory
is located in `/opt/cuckoo_venv/` run

```
virtualenv /opt/cuckoo_venv/
cd /opt/cuckoo_venv/
```
 
This will create the virtualenv and copy inside all required executables. To start working on the virtualenv run

```
source bin/activate
```

from within the virtualenv root directory (in this case `/opt/cuckoo_venv`) and install the dependencies from the
`requirements.txt` file located in the root of the cuckoo source tree.

```
pip install -r /opt/cuckoo/requirements.txt
```

Some development libraries might be required for the python libraries to build correctly, at the time of writing the following `-dev`
packages are required and can be installed by running

```
apt-get install python-dev libffi-dev libssl-dev libxml2-dev libxslt1-dev libjpeg-dev libvirt-dev libgeoip-dev libfuzzy-dev
```

with root privileges.


## Configuration

### cuckoo.conf

The first file to edit is `conf/cuckoo.conf`, it contains the generic configuration options that you might want to verify before launching Cuckoo.
The file is largely commented and self-explaining, but some of the options you might want to pay more attention to are:

- `machinery` in `[cuckoo]` that defines which Machinery module you want Cuckoo to use to interact with your analysis machines. The value must 
be the name of the module without extension (ie: VirtualBox for the `virtualbox.conf` machinery configuration file)
- `ip` and `port` to define the bind address for the result server
- `connection` in the `[database]` section to define the location, username and password (using the default [SQLAlchemy Database URIS format](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls))
of the database to connect to in order to store and retrieve analysis tasks and their results

### auxiliary.conf

This file defines the auxiliary files and scripts that are run together with the malware analysis job. The most common solution is to configure, as
is usually the default, the `tcpdump` option to point to a valid [TCPDump](http://www.tcpdump.org/) binary to intercept and analyse network traffic on the host.

### machinery.conf

This script defines the particular virtualization machinery that will be used to manage the virtual hosts. Due to the limited scope of this guide
the `VirtualBox` virtualization tool-chain will be assumed, please refer to the appropriate chapter for installation and configuration instructions.

The most important options are `mode`, to define whether to run with a graphical user interface or via the headless commands (more likely on a server),
the `path` to the VBoxManage main VirtualBox executable and a `machines` comma separated lists of hosts that correspond to the available configured 
virtual images to spawn, restore from snapshot, run the malware analysis on and destroy.
Each of the values present in this list requires a `[NAME]` section in the configuration file (NAME being the name of the virtual host) to define
the specific parameters for that given virtual machine.

The crucial configuration options that **MUST** be define for the process to work are:

- `platform` to define the type of operating system cuckoo need to expect on the restored host, so far only `windows` is supported
- `ip` that specifies the (usually static) ip configuration of the virtual host to allow cuckoo to communicate with it and assign analysis tasks. Note that this value could
ideally be dynamically configured, but having static addressing eases attribution (which host did what).
- `snapshot` to specify which snapshot to use to restore the virtual machine from, in order to allow reproducibility in test runs.
- `interface` to define the interface that will be used to dump all network traffic from this host during analysis.

### memory.conf

The Volatility tool offers a large set of plugins for memory dump analysis. Some of them are quite slow. In volatility.conf lets you to enable or disable the plugins of your choice.
In order to use Volatility there are two different requirements that are to be met:
- enable it in processing.conf (see relevant section)
- enable the `memory_dump` in the main cuckoo configuration

In the basic section the profile can be identified with the `guest_profile` tag name and the retention of the produced memory dump set with the `delete_memdump` option.
For most applications the default configuration and profiles will suffice.

### processing.conf

This files enables/disables the various processing modules that are available during the analysis to collect information, each located under the `modules/processing` directory.

## Running

A systemd service file can be defined in `/lib/systemd/system/cuckoo.service` as

```
    [Unit]
    Description=Main Cuckoo service wrapper
    After=network.target mongod.service
    
    [Service]
    User=cuckoo
    Group=cuckoo
    Restart=on-failure
    RestartSec=10s
    ExecStart=/opt/cuckoo_venv/bin/python2.7 cuckoo.py --debug
    WorkingDirectory=/opt/cuckoo
    
    [Install]
    WantedBy=multi-user.target
```

enabled by running with root privileges the command

```
systemctl enable cuckoo
```

and started with

```
systemctl start cuckoo
```

If the process starts successfully you can then consult its logs with `journalctl -u cuckoo` and verify that the line
`INFO: Waiting for analysis tasks.` is present.

# Cuckoo API Server

The cuckoo API server is a small [Bottle](https://bottlepy.org/docs/dev/) application that runs on the same
system the main server is on and exposes a subset of the full interface that is available on the main Cuckoo
web application. There is currently no _strict_ need for the API server, but it's very useful for small monitoring
scripts and automation tasks.

## Requirements

All requirements are already satisfied by the `requirements.txt` list file in the main cuckoo project folder, so running
the application should be straightforward.

## Configuration

The API configuration file resides in `conf/api.conf` in the main cuckoo installation directory and is auto-loaded
from the Bottle executable when running. The API configuration file is commented and self-explanatory, the most important
configuration that **MUST** be set in order for the API to work is the `url` value under the `api` section that must point
to the FQDN of the cuckoo web interface (refer to the appropriate chapter for configuration).

The configuration file specifies a number of named sections, identified by the `[name]` notation, that configure how the single
route (or API resource) behaves. Various configuration options are available for each specific endpoint, the most common
ones that are usually useful to configure are:
- enabled: a `yes` or `no` value that handles whether that particular resource is available
- status: a `yes` or `no` value to enable a callback URL from the main page
- rps: a value in the LIMIT/s format, where LIMIT is the maximum number of requests per second this endpoint can satisfy. Note that
this limit applies to *all* clients.
- rpm: a value in the LIMIT/m format, where LIMIT is the maximum number of requests per minute this endpoint can satisfy. Note that
this limit applies to all clients.

## Running

The process is usually best managed with a dedicated systemd service, defined in `/lib/systemd/system/cuckoo-api.service`,
with the following content:

```
    [Unit]
    Description=Cuckoo API service wrapper
    After=network.target mongod.service cuckoo.service
    Wants=cuckoo.service
    
    [Service]
    User=cuckoo
    Group=cuckoo
    Restart=on-failure
    RestartSec=10s
    ExecStart=/opt/cuckoo_venv/bin/python2.7 utils/api.py
    WorkingDirectory=/opt/cuckoo
    
    [Install]
    WantedBy=multi-user.target
```

Note that this service lists, in the `After` section of the service file, the `cuckoo.service` dependency and requires it
to be started in the `Wants` section.

The API service can be enabled by running with root privileges the command

```
systemctl enable cuckoo-api
```

and started with

```
systemctl start cuckoo-api
```

If the process starts successfully you can then consult its logs with `journalctl -u cuckoo-api`, a series of lines like
```
Bottle <VERSION> server starting up (using WSGIRefServer())...
Listening on http://localhost:<PORT>/
Hit Ctrl-C to quit.
```
where VERSION is the current Bottle version that is installed (v0.12.9 being the latest at time of writing) and PORT is the
default port the API is listening on.

## API Documentation

Due to the active development state of the API server some of its features might change without notice, please consult the
the page at `https://github.com/spender-sandbox/cuckoo-modified/blob/master/docs/book/src/usage/api.rst` for the
latest documentation.

# Cuckoo WEB Interface

The cuckoo web interface is a powerful and complete interface that allows the user to view, submit and
browse the results of analysis tasks. It is a [Django](https://www.djangoproject.com/) project that resides
in the `web` sub-directory of the main cuckoo tree.

## Requirements

All project requirements should already be satisfied by running the web interface from the same virtualenv
the cuckoo main component is run from.

## Configuration

All web interface configuration files are located under the main cuckoo directory, in the `web/web/local_settings.py` file. This
file defines a number of python variables that are loaded by the Django project at startup. Some of the most useful configuration 
options are:

- MAX\_UPLOAD\_SIZE to define the maximum size, in bytes, of a binary to be submitted for analysis
- LANGUAGE\_CODE to customize the default language for the installation of the web interface
- DEBUG to enable debugging of the application. **DO NOT** enable this option when running in production mode
- ALLOWED\_HOSTS to define a list of FQDNs, ip and networks from which to accept connections. Please note that when running
the web interface behind a proxy server (like Nginx) this option will effectively only "see" the source IPs as those
of the fronting proxy host.

Please refer to the official documentation [here](https://downloads.cuckoosandbox.org/docs/usage/web.html#configuration)
and [here](https://github.com/spender-sandbox/cuckoo-modified/blob/master/docs/book/src/usage/web.rst) for further
configuration options

## Running

The project can either be run manually from the management server, by running the command

```
python manage.py runserver
```

using the python from the virtualenv in the `web` sub-directory, or can be run with an application server. Due to the
large number of available application servers and the nuances of their configuration, the choice is left for the reader.

# VirtualBox

While cuckoo sandbox supports a number of different virtualization technologies, [VirtualBox](https://www.virtualbox.org/wiki/VirtualBox)
is the most commonly used, stable and easy to use for small to medium scale virtualization deployments.

## Installation

To install VirtualBox on Debian the following packages are needed:

- virtualbox
- virtualbox-guest-additions-iso
- linux-headers for the running kernel

If needed the `virtualbox-qt` package can be installed as well, allowing the user to run the VirtualBox graphical user interface
to configure and manage the virtual machine(s).

## Configuration

There is no further VirtualBox configuration needed, except adding the designed user, in this guide the `cuckoo` user, to the `vboxusers` UNIX group by running the

```
adduser cuckoo vboxusers
```

command with root privileges. After this step it is recommended to reboot the host to make sure that all configurations are correctly applied and that the
VirtualBox kernel modules are loaded at boot time. You can check whether this happened correctly by running the command

```
lsmod  | grep vb
```

as root and by verifying that the output looks like

```
    vboxpci                22921  0
    vboxnetadp             25540  0
    vboxnetflt             27648  0
    vboxdrv               379704  3 vboxnetadp,vboxnetflt,vboxpci
```

The names or versions of the kernel module might change in future releases of VirtualBox, but the `vbox*` naming should remain. Running the VirtualBox
interface or trying to boot a virtual machine will trigger an error if the modules are not correctly loaded or configured.

Please refer to the appropriate chapter for the next steps in configuring the guest system.


# Guest VM

When cuckoo runs a malware or analyses a possibly suspicious website a number of bad things might happen on the host
that runs the analysis itself, therefore it becomes necessary to have a reliable way of starting from a known-good
configuration for each test run, both to avoid having to reinstall or reconfigure the host each time and to ensure that
each test run is repeatable and isolated from other tests. In order to accomplish this the most most common and convenient
technique is to use a virtual machine whose state is restored from a known snapshot and then destroyed once the analysis is
complete.

## Installation

Create a virtual machine using a windows 7 installation image with User Access Control disabled, please refer to the official
VirtualBox documentation on how to create a virtual machine and to the [official Microsoft documentation](https://support.microsoft.com/en-us/help/975787/guided-help-adjust-user-account-control-settings-in-windows-7-and-windows-8)
to disable UAC on Windows.

### Python

Install Python in the virtual machine, you can refer to the [official page](https://www.python.org/getit/) to download the appropriate
installer for version 2.7+ of the language. The optional [Python Image Library](http://www.pythonware.com/products/pil/) can be installed
to take screenshots of the virtual machine screen during the analysis process.

### Windows Settings

Disable windows firewall and automatic updates, the former to avoid windows prevent connections in and out of your virtual environment
therefore polluting the test results and the latter to make sure that no unexpected traffic is generated during the analysis due to
windows trying to update itself. Please refer to official Microsoft documentation on how to do this for your Windows operating system version.

### Networking

In order to let the virtual host connect to the Internet you should make sure a repeatable and working configuration is enabled on the guest,
a static ip address is recommended so that the cuckoo stack running on the host can connect to the python agent (more on that later) running
inside the virtualized environment. Refer to the official VirtualBox documentation for setup.

### Python Agent

Cuckoo uses a tiny Python script running on the guest to run, analyse malware and fetch the results from the guest itself. The agent is located in the
root directory of the Cuckoo repository in the `agent.py` file. This file can be copied in the `Startup` folder of the windows guest to make sure it
is run each time at boot and to be already running when the guest is restored from the snapshot.

## Preparing the snapshot

Once all configuration is completed **make sure to reboot the guest and that the python agent is running correctly** and create a snapshot of the
running host. The name of this snapshot will then be the one to use in cuckoos configuration.

It is recommended to backup and store the virtual machine and its configuration in a safe place for analysis reproducibility and for easier restoration
should anything go wrong during the test/setup phase of the virtual machine itself.
