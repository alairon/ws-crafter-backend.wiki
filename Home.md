## Introduction 
**WS Crafter** is an open source database/deck builder based on Bushiroad's card game, [Weiß (Weiss) Schwarz](https://en.ws-tcg.com/). This project is powered by [Node](https://nodejs.org), [Express.js](https://expressjs.com) and [PostgreSQL](https://www.postgresql.org/) with hosting at [Heroku](https://ws-crafter-backend.herokuapp.com). Older builds of this project used [MySQL](https://www.mysql.com).

This wiki will cover the backend components of WS Crafter. If you are looking for documentation regarding some of the frontend, that will be made available at a later date (along with its repo).

## Wiki Sections
[About](About-WS-Crafter) | [Setup](Setup) | [Technical](Technical-Details)
:---: | :---: | :---:
![info icon](img/large-56px/info.svg) | ![gear icon](img/large-56px/tool.svg) | ![book icon](img/large-56px/book.svg)
Information about the project | A guide to installing, configuring and running the program | Technical information behind WS Crafter

## Development Build
Master: [![Build Status](https://travis-ci.com/alairon/ws-crafter-backend.svg?branch=master)](https://travis-ci.com/alairon/ws-crafter-backend)<br>

## Deployment Build
Heroku: [![Build Status](https://travis-ci.com/alairon/ws-crafter-backend.svg?branch=heroku)](https://travis-ci.com/alairon/ws-crafter-backend)

The app is deployed from the heroku branch and contains unique configurations that are not suitable for local development and testing. For those builds, please use the master or other branches.