# Meeting time
* 2021-08-26 @ [13:00 UTC](https://www.timeanddate.com/worldclock/fixedtime.html?year=2021&month=08&day=26&hour=13&min=0&sec=0&msg=MapServer+PSC+Meeting)
* 1 hour in length

# Meeting Location

* IRC channel: #mapserver on irc.libera.chat ([connect in browser](https://web.libera.chat/#mapserver) or see other [connection methods](https://libera.chat/guides/clients))

# Meeting Agenda

* 8.0.0 release plan discussions
  * review major items outlined on [release plan](https://github.com/mapserver/mapserver/wiki/MapServer-8.0-Release-Plan)
  * do we modify proposed release schedule?
* community feedback / discussions
* SECURITY.md terms
* ossfuzz
* next meeting date

# Log

* https://gatewaygeomatics.com/dl/irc-mapserver/2021-08-26.html

# Minutes

* Attending: Steve, Jeff, Seth, Even, Daniel

* Agenda item: discuss the 8.0 release plan and timeline (plan: https://github.com/mapserver/mapserver/wiki/MapServer-8.0-Release-Plan)

  * timing:
    * steve: would like to move feature freeze a week or 2
    * even: only one beta is needed
    * steve: maybe FF on 9/17, 8.0 final on 10/8
    * jeff: ok, proposal:
      * Feature freeze: Fri. September 17, 2021
      * 8.0-beta: Fri. September 24, 2021
      * 8.0-rc1: Fri. October 1, 2021
      * 8.0 (final): Fri. October 8, 2021
  * Config file RFC
    * steve: missing forcing plugins to reference the config file
    * seth: do all users have to use config file, with 8.0 ?
    * steve: yes
    * even: will config file be searched in /etc/ on Unix?
    * steve: no default location at moment
    * jeff: what about wildcards, searching for multiple mapfiles through the config file?
    * steve: MS_MAP_PATTERN must be set in config file
    * daniel: MS_MAP_PATTERN can be a regex
    * steve: will update wiki RFC, jeff to publish
    * even: use the make install target of cmake, to find config in /etc
    * steve: thanks Even for msautotest passing with the config changes
  * OGCAPI
    * steve and jeff to meet to cleanup final parts

* Agenda item: SECURITY.md feedback
    * even: only support current stable release, and the previous branch
    * daniel: patch the last release branch of the two most recent major releases
    * jeff: that is what was my initial suggestion in thread, current stable release plus previous branch (so after the 8.0 release this will mean we support 8.0.x and 7.6.x)

* Other items:

  * seth: working on MapServer slide for the FOSS4G presentation

* Next meeting: September 30th