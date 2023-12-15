This document explains how to set up a local clean gokb server and synchronise the data with the live GoKB server. 

# Base Server

These instructions are based on a Ubuntu Server 22.04 LTS 

## Background

Always worth checking base packages are up to date

    sudo su - root
    apt-get update
    apt-get dist-upgrade

## Required Dependencies

### Java

GOKb v9 needs java 11

    sudo apt-get update
    sudo apt-get install openjdk-11-jdk

### Tomcat

The app needs a java container - tomcat is the default deployment choice. See the info at 
https://linuxize.com/post/how-to-install-tomcat-9-on-ubuntu-20-04/ for more details.

### Opensearch

v9 is tested against Opensearch 2.6. To install, chose the Linux (or Docker) install for the latest 2.x version at https://www.opensearch.org/lines/2x.html.

### PostgreSQL

GOKb 9 uses PostgreSQL. PostgreSQL can be installed directly or via docker. This document uses a local install.

    apt-get install postgresql

The default app config insulates installers from postgres location by using a domain name of pghost in the config. If you're using a local install, add pghost to /etc/localhost as follows

    127.0.0.1 localhost pghost

# Configuration

The default app configuration is contained in `application.yml` and `application.groovy` in `/grails-app/conf/`.

## Database Configuration
As root

    sudo su - postgres
    psql
    CREATE DATABASE gokb;
    CREATE USER knowint WITH PASSWORD 'knowint';
    GRANT ALL PRIVILEGES ON DATABASE gokb to knowint;
    \q

(These values match the default values in the war file [prod] configuration)

For PostgreSQL Version 15+ 
    
    psql
    GRANT ALL PRIVILEGES ON SCHEMA public TO knowint;
    \q

    
# Application Install

## Download and install

You can grab war from github or build yourself locally --

    service tomcat stop
    cd /opt/tomcat9/webapps
    wget https://github.com/openlibraryenvironment/gokb/releases/download/v9.0.4/gokb-9.0.4.war
    mv gokb-9.0.4.war gokb.war
    chown tomcat:tomcat gokb.war

Tomcat should autodeploy the war. If you downloaded the war as root, the deployment folder should still be owned by tomcat:tomcat

## Startup
tomcat can be stopped/started as root with

    service tomcat start

or later on

    service tomcat restart

## Validate/Test Installation

Check /opt/tomcat9/logs/catalina.out for any obvious errors, then check the DB (As root)

    psql -h pghost --password gokb knowint
        ## Password knowint or your local variant
    \dt
        ## You should see gokb tables including title_instance - 
    \d title_instance
        ## You should see the table definition for title_instance

# Configuring Domain Access

For setting up Access Control for the domain classes, see [[Configuring Domain Access]]

# Sync Scripts

For importing data from another GOKb instance, see [[Synchronizing-GOKb-instances]]
