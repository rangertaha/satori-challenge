# satori-challenge

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Projects for my open data channels on satori.com. Each one is a small Python feed that publishes to a Satori RTM channel. air-traffic and worldwide-news-analytics have supervisor configs. Satori's open data service has since shut down, so these no longer run as is.

* air-traffic: live flight positions from the Flightradar24 feed
* web-servers-online: hosts answering on port 80 from zmap scans, with GeoIP locations
* worldwide-news-analytics: news articles taken off a Redis queue, published without the article body (articles with no body are skipped)
* net-traffic: a network traffic feed that was started but never written

## Requirements

* Python 2.7
* [Satori Python SDK](https://github.com/satori-com/satori-rtm-sdk-python)
* Redis and the `redis` Python package (worldwide-news-analytics)
* `python-geoip` and `python-geoip-geolite2` (web-servers-online)
* [zmap](https://github.com/zmap/zmap) (web-servers-online)

## Installation

air-traffic and worldwide-news-analytics have requirements files.

    cd air-traffic
    virtualenv env
    source env/bin/activate
    pip install -r requirements.txt

Set `appkey`, `role` and `secret` at the top of each script for your channel.
