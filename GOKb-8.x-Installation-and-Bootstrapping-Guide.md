This document explains how to set up a local clean gokb server and synchronise the data with the live GoKB server. 

# Base Server

These instructions are based on a Ubuntu Server 16.04 LTS 

## Background

Always worth checking base packages are up to date

    sudo su - root
    apt-get update
    apt-get dist-upgrade

## Required Dependencies

### Java

gokb needs java 8. The Webupd8 team provide  a ppa: https://launchpad.net/~webupd8team/+archive/ubuntu/java

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    apt-get install oracle-java8-installer
    ## Accept the license agreement screen

### Tomcat

The app needs a java container - tomcat is the default deployment choice. See the info at 
https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-16-04 for more details.

### Elasticsearch

v8 is tested against ES 5.6.10. As root::

    wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/5.6.10/elasticsearch-5.6.10.deb
    dpkg --install ./elasticsearch-5.6.10.deb

### PostgreSQL

GOKb 8 has migrated to PostgreSQL. PostgreSQL can be installed directly or via docker. This document uses a local install.

    apt-get install postgresql

The default app config insulates installers from postgres location by using a domain name of pghost in the config. If you're using a local install, add pghost to /etc/localhost as follows

    127.0.0.1 localhost pghost


# Configuration

The default app configuration is contained in `application.yml` and `application.groovy` in `/grails-app/conf/`. This configuration can be overridden by placing a configuration file 

## Database Configuration
As root

    sudo su - postgres
    psql
    CREATE DATABASE gokbg3;
    CREATE USER knowint WITH PASSWORD 'knowint';
    GRANT ALL PRIVILEGES ON DATABASE gokb to knowint;
    \q

(These values match the default values in the war file [prod] configuration)

    
# Application Install

## Download and install

You can grab war from github or build yourself locally --

    service tomcat8 stop
    cd /var/lib/tomcat8/webapps
    wget https://github.com/openlibraryenvironment/gokb/releases/download/v8.0.1/gokb-8.0.1.war
    mv gokb-8.0.1.war gokb.war
    chown tomcat8:tomcat8 gokb.war

Tomcat should autodeploy the war. If you downloaded the war as root, the deployment folder should still be owned by tomcat8:tomcat8

## Startup
tomcat can be stopped/started as root with

    service tomcat8 start

or later on

    service tomcat8 restart

## Validate/Test Installation

Check /var/log/tomcat8/catalina.out for any obvious errors, then check the DB (As root)

    psql -h pghost --password gokb knowint
        ## Password knowint or your local variant
    \dt
        ## You should see gokb tables including title_instance - 
    \d title_instance
        ## You should see the table definition for title_instance

# Configuring Domain Access

For setting up Access Control for the domain classes, see [[Configuring Domain Access]]

# Sync Scripts

The sync scripts are written using groovysh, sdkman is a handy way to manage groovy and grails installations:

    sudo apt-get install zip
    curl -s "https://get.sdkman.io" | bash
    source "/home/ubuntu/.sdkman/bin/sdkman-init.sh"     # Only needed first time
    sdk use groovy
    # Prompted, reply "Y"

It's probably best to clone the source repository to get the scripts

    git clone https://github.com/openlibraryenvironment/gokb.git
    git checkout development
    cd scripts
    
We assume your purpose in cloning here is to copy the data rather than create a like-for-like duplicate of the gokb server (With users, curatorial groups, etc, etc). The order is important - we suggest Orgs, Titles, Platforms, Packages

## Orgs Data

Get orgs data. Create a config file for orgs upload - edit **./sync-gokb-orgs-cfg.json** and add the following. You may adjust values to match local upload user/pass account.

    {
        "uploadUser":"admin",
        "uploadPass":"admin",
        "resumptionToken":null
    }

And run the update

    groovy ./sync_gokb_orgs.groovy

First time through grape will download all required dependencies, may take a moment... Eventually you should see status messages downloading blocks of orgs data and then a series of 200 OK responses showing that orgs are being loaded.

Check the orgs loaded::

    psql -h pghost --password gokb knowint
    ## Enter knowint pw
    select o.kbc_id, c.kbc_name from kbcomponent as c join org as o on c.kbc_id = o.kbc_id;

## Title Data

Get titles data. Create a config file for titles upload - edit **./sync-gokb-titles-cfg.json** and add the following. You may adjust values to match local upload user/pass account.

    {
        "uploadUser":"admin",
        "uploadPass":"admin",
        "resumptionToken":null
    }

And run the update

    groovy ./sync_gokb_titles.groovy

