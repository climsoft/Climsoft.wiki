---
**This document is currently a incomplete draft and has not been agreed**

---

# Overview

Climsoft was originally implemented using the Microsoft Access database and evolved to use Visual Basic and MySQL. Version 4 was rewritten in Visual Basic .NET and released as open source under a GPL v3 licence.

This document outlines implementational details for a future version of the software called _Climsoft CDMS_.

We will refer to previous versions of Climsoft, that were limited to Microsoft Window, as _Climsoft Desktop for Windows_.

In 2019-2020, an additional interim product called _Climsoft Web Entry_ will be created to provide a multi-device solution by providing an interface that can be used from any device with a web browser.

The Climsoft [5 year roadmap](https://github.com/opencdms/Climsoft/wiki/Climsoft-Roadmap) gives details of the time frame over which we will retire Climsoft Desktop for Windows, and also retire Climsoft Web Entry and replace these with a multi-device/multi-platform solution called Climsoft CDMS.

Climsoft CDMS is intended to have a single code base (simplifying development) whilst providing web, desktop and mobile apps on multiple platforms including:

- Desktop solutions for Windows, Linux and MacOS
- Mobile app versions for iPhone and Android, available through app stores
- A fully functional version accessible over the web that can also be used offline when a connection to the internet is not available.

Climsoft CDMS aims to implement all of the required sections of the [WMO Climate Data Management System Specifications](http://www.wmo.int/pages/prog/wcp/wcasp/RA-I/documents/reference_materials/climate_data_monitoring/CDMS/wmo_1131_en.pdf), thus becoming a WMO-certified CDMS.

## Principles

The software architecture for Climsoft CDMS is guided by the following principles:

1. Be guided by the WMO Climate Data Management System Specifications
2. Continue to build and utilise open source software
3. Encourage progress towards [5* open data](https://5stardata.info/en/), e.g. pdf -> xls -> csv -> rdf -> lod (linked open data)
4. Prioritise development of the Climsoft server software, including the API and business logic, first. Initially implementing a prototype with a disposable client
5. Single solution/code base, not duplicating capabilities with separate code for different platforms
6. Microservices?

# Climsoft CDMS Server

## Operating Systems

Recommend and supported Operating System

Linux over Windows (open source principle, Linux is mainstream for web)

### Ubuntu

- Already in use by some Climsoft users
- Defacto OS for geospatial (e.g. adopted for [OSGeo Live](https://live.osgeo.org)
- Building software for Enterprise Linux like CentOS is more difficult

## Databases

### PostgreSQL (PostGIS)

### MySQL / MariaDB

[Issues](https://docs.djangoproject.com/en/2.1/ref/contrib/gis/db-api/#module-django.contrib.gis.db.backends)

## Web server

### NGINX

Most documentation for the modern frameworks switched to NGINX, Apache2 still the focus for traditional LAMP

## Programming Languages

### Python

 vs Rails vs NodeJS

Python scientific, geospatial, flexible

### R

Existing products

## Frameworks

[Python web frameworks](https://hackernoon.com/top-10-python-web-frameworks-to-learn-in-2018-b2ebab969d1a) include:

- Microframeworks (e.g. Flask)
- Full stack framework (e.g. Django)
- Scientific/analytic frameworks (e.g. Dash)

### Django

- Using Django (GeoDjango) vs a lightweight microframework or scientific frameworks (e.g. Dash vs [Shiny](https://community.rstudio.com/t/discussion-when-is-shiny-a-good-choice-vs-when-is-it-not-the-right-tool-for-the-job/707))
- Django pritorises security and development time. Extra capabilities already exist if required
- Possibility of developing additional simple services in Django for Met Services that consume the Climsoft CDMS API

## API

- Business logic in python, not in database and not in client
- Possible [options](https://djangopackages.org/grids/g/rest/)

### Django Rest Framework

[vs TastyPie](https://stackoverflow.com/questions/7303313/what-are-the-differences-between-django-tastypie-and-djangorestframework)

## Server-side solution

Currently, the anticipated main components of the server-side solution are:

- [Ubuntu 20.04+](https://www.ubuntu.com/about/release-cycle)
- [PostGIS](https://postgis.net/) database
- [Nginx](https://www.nginx.com/)
- [Let's Encrypt](https://letsencrypt.org/)
- [Ansible](https://www.ansible.com/)
- [Python 3](https://www.python.org/)
- [GeoDjango](https://docs.djangoproject.com/en/2.1/ref/contrib/gis/)
- [Django Rest Framework](https://www.django-rest-framework.org/)
- [Gunicorn](https://gunicorn.org/)
- [Celery](http://www.celeryproject.org/)
- [RabbitMQ](https://www.rabbitmq.com/)
- [Supervisor](http://supervisord.org/)
- [Virtualenv](https://pypi.org/project/virtualenv/)
- [Memcached](https://memcached.org/)


# Climsoft CDMS Client

- Single solution/code base
- Hybrid app (Cordova/Ionic) vs Native / React Native
- Offline-first

From the outset, recognising that a lightweight prototype web client may exist for a short time primarily for testing API and business logic (principle #3).

### Angular

- Web
- ReactJS and React Native

### Ionic

- Ionic components vs bootstrap?
- Hybrid apps targeting mobile (smart phone / tablet). App can access camera, and reminders etc.
- Android, iOS
- Desktop (Electron)
