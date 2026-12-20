# satori-challenge

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Projects for my open data channels on satori.com. Each one is a small Python feed that publishes to a Satori RTM channel, run under supervisor. Satori's open data service has since shut down, so these no longer run as is.

* air-traffic: live flight positions from the Flightradar24 feed
* web-servers-online: hosts answering on port 80 from zmap scans, with GeoIP locations
* worldwide-news-analytics: news articles taken off a Redis queue, without the article body
* net-traffic: a network traffic feed that was started but never written

## Requirements

* Python 2.7
* [Satori Python SDK](https://github.com/satori-com/satori-rtm-sdk-python)
* Redis (worldwide-news-analytics)
* [zmap](https://github.com/zmap/zmap) (web-servers-online)

## Installation

Each project has its own requirements file.

    cd air-traffic
    virtualenv env
    source env/bin/activate
    pip install -r requirements.txt

Set `appkey`, `role` and `secret` at the top of each script for your channel.
