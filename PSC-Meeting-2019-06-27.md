# Meeting time
* 2019-06-27 @ [13:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?year=2019&month=6&day=27&hour=13&min=0&sec=0)
* 1 hour in length

# Meeting Location

_Note: starting on IRC and will move to Jitsi if necessary..._

* IRC channel: #mapserver ([connect in browser](https://webchat.freenode.net/#mapserver))
* Jitsi: https://meet.jit.si/MapServerPSC

# Meeting Agenda

* MapServer release scheduling
  * 7.4.1 
  * 7.6
  * 8.0
* MapCache release ([release plan draft](https://github.com/mapserver/mapserver/wiki/MapCache-1.6.2-Release-Plan))
* Jerome's SLD enhancement RFC - https://mapserver.org/development/rfc/ms-rfc-124.html
* Github applications:
  * backporting (https://github.com/tibdex/backport) - already in use
  * stale (https://probot.github.io/apps/stale/)
* MapServer OSGeo Live: who is interested in participating?
* WFS 3.0 - did anyone attend the OGC hack-a-thon?
* MapServer demo(s) re-do... (@rgreenwood/@sdlime)
* Host organization for a MapServer budget?
* PSC meeting schedule

# Minutes

* log: http://irclogs.geoapt.com/mapserver/%23mapserver.2019-06-27.log
* attending:
  * Steve
  * Jeff
  * Jerome
  * Even
  * Daniel
  * Rich
  * Jukka
  * Seth
* release scheduling
  * 7.4.1
    * Steve: thinking of 7.4.1 in a couple weeks
    * Even: not that many changes since release https://github.com/mapserver/mapserver/commits/branch-7-4
    * Jeff: a few important changes came right after 7.4.0, so +1 for a 7.4.1
    * Jukka: better to release
    * Steve: proposes 10 July for 7.4.1
    * Jeff: better on a Friday- 12 July
  * 7.6
    * Steve: list of ideas https://github.com/mapserver/mapserver/wiki/Minnesota-2019-Codesprint
    * Seth: possibly automate mapscript documentation
    * Jerome: parts of SLD work ready for a PR (https://mapserver.org/development/rfc/ms-rfc-124.html))
    * Steve: potentially a 7.6.0 by end of summer
    * Daniel: pushing to have MapML support ready by end of August (https://mapserver.org/development/rfc/ms-rfc-123.html)
    * discussion on FOSS4G presentations
    * Daniel: we need a 7.6 release page
  * 8.0
    * Steve: mentions WFS3 / OGC API will likely be for 8.0 release
    * Jeff: wants to do a website refresh
* MapCache release
  * Jeff: drafted release plan https://github.com/mapserver/mapserver/wiki/MapCache-1.6.2-Release-Plan
  * Daniel: recommends that Jeff mentor Jerome for release
  * Jerome and Jeff accept that plan
  * Task: Jerome & Jeff to work on release plan
* "Stale" github app
  * Seth: proposed this on mailing list https://lists.osgeo.org/pipermail/mapserver-dev/2019-May/015765.html
  * Even: QGIS team uses it https://github.com/qgis/QGIS/blob/master/.github/stale.yml
  * Discussion on possible settings for closing inactive tickets (year versus sooner)
* Next meeting
  * 25 July
    
