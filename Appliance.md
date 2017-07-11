The current state of the application is an `Alpha Technological Preview`

# Appliance

Once the appliance ISO is downloaded it can be booted on any system providing a x86_64 architecture with or without a hard drive. The hard drive is required for persistence of configuration, but the appliance can run from memory just as well.

# Configuration

The appliance will boot and look for DHCP addressing on the primary network interface. A secondary network interface can be provided for network monitoring and proxying configuration, but is not required for normal operation.

Connect to the assigned IP address with a browser to access the configuration panel. Default username and password are `admin`/`admin`. The following options are available from the configuration panel.

## Remote Analyser Configuration

This section handles the configuration of the remote analysers that are avialable to the appliance. Any field left blank will configure the appliance to not use the remote system. Note that api keys, usernames and passwords cannot be retrieved from the webpage and will not be displayed in other ways than a series of asterisks, for security reasons. Similarly, any malformed or invalid credentials will be accepted with no message, disabling the use of the remote system.

- Virustotal API Key: key for the [Virustotal](https://www.virustotal.com/) api
- Safebrowsing API Key: key for the [Safebrowsing](https://safebrowsing.google.com/) scan service
- Sandbox Username: remote sandbox username
- Sandbox Password: remote sandbox password

## Phishtank Configuration

The [PhishTank](https://www.phishtank.com/) service provides a list of malware or phising sites that are available for public consumption. In order to avoid overloading the remote system by downloading the list too often, please register an API key on the site. The `Phishtank Update Period` field specifies, in seconds, the delay with which the appliance will download the list and update the blocked domains in its configuration. Any value larger than `3600` seconds (1 hour) will default back to that amount, as per standing service agreement.

## Network interfaces

This section deals with the network configuration of the appliance. Modifications to this section might require the user to reconnect to the appliance by accessing a different IP or can make the system unreachable, please modify with care.

- Interface 0: the primary network interface, it's the one the configuration web interface listens on and primary traffic interface.
- Dynamic address: selects wether the appliance should be statically configured or use DHCP to obtain an address.
- IP address: static ip address of the appliance
- Netmask: network netmask
- Gateway: network gateway for internet connection
- Primary DNS: primary name resolver
- Secondary DNS: secondary name resolver

The following interface is optional, can be used to monitor traffic for the various other services that can be configured later. Refer to the relevant section for its documentation.

- Interface 1: secondary monitor interface.
- IP address: static ip address of the monitor interface
- Netmask: network netmask
- Gateway: network gateway, if one is needed

## Proxy

The appliance exposes an HTTP/HTTPS proxy to filter the connections and manage the traffic that is sent to/through it. There is currently no certificate handling mechanism in place, a user can upload a custom certificate for HTTPS proxying, but the default certificate for SSL Bumping is generated on the host and, at current state of progess, cannot be changed from the configuration interface. A step exists for that feature in the roadmap, in the meantime it is possible to manually install the certificate as trusted on any client by downloading it from [here](https://download.atalayasec.net/CA.pem)

- Service status: enable or disable the proxy service
- SSL Bumping: enable or disable SSL interception to allow the scanners to check even encrypted connections and content. Note that this is to all effects a Man In The Middle configuration, so expect reduced performance - especially on slower hardware - and security warning from all mayor browsers.
- HTTPS: enable or disable https proxy
- HTTPS Certificate: configure a custom https certificate for the https proxy service
- Port: proxy port
- Mode: available modes are `monitor` and `block`. **Block** mode forbids the user to access a resource that is marked as suspicious or malicious from any analyser service, while **monitor** only logs the results of the scans.

## Suricata

[Suricata](https://suricata-ids.org/) is an open source thread detection system that allows the user configure a set of rules against which to match the traffic from the `Interface 1` (configuration above) to log and/or block that traffic.

- Service status: enable or disable the Suricata service
- Upload unknown files: selects wether to upload the unknown files that are found via the Suricata service to the remote sandbox or scanner for analysis.

## IPTables

The appliance can be configured to act as a full proxy, forcing all the traffic to go though it and appear to the destination as originating from it. In this configuration all the clients must configure the appliance primary interface IP as their internet gateway.

- Natting: enable or disable the natting service

## Remote Syslog Logging

In order to provide better threat detection and to offload the logging to another system a remote syslog server can be provided. All appliance logging will then be forwarded, via the standard UDP protocol, to the specified server for storage and analysis.

- Enable remote syslog: enable or disable remote logging
- Host: the address of the remote syslog server, can be IP or domain.
- Port: the UDP port for the remote syslog server.