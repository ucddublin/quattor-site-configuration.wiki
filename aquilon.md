# The Quattor/Aquilon Configuration Management System

This page describes how to build a Quattor/Aquilon configuration management system for the deployment of new hosts and the configuration of running hosts.

## Installation of the Quattor/Aquilon Configuration Management System

- Install and configure CentOS 7 on the Raspberry Pi according to the [standard server configuration](standard-server-configuration).
- Install the main [repositories and software](aquilon/repositories-and-software) for the Quattor/Aquilon system.
- Install and configure the stand-alone [Kerberos service](aquilon/kerberos).
- Install and configure the [PostgreSQL database](aquilon/postgresql-database).
- Build the Aquilon [protocol buffers](aquilon/protocol-buffers) and test the installation.
- Configure the [Aquilon broker](aquilon/broker).
- Configure the [Git repository](aquilon/git) for the Template King.
- Install and configure the [Apache web server](aquilon/apache).
- Configure the [AII server](aquilon/aii).
- Configure [syntax highlighting for pan language in Vim](aquilon/vim).

## Starting a Site with Quattor/Aquilon

- Configure the first [Aquilon broker users](aquilon/users).
- Start the [computing site with Aquilon](aquilon/start-site).
- Download the [Quattor template library](aquilon/template-library).
- [Download the pan code](aquilon/pan-code) for the computing site.

## Configuring Hosts with Quattor/Aquilon

- [Deploy a new host](aquilon/deployment) with the Quattor/Aquilon system.
