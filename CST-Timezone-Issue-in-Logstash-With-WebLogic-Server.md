## [Issue](https://github.com/flyisland/elk4ofm/issues/7)
Got below issue:
> Failed parsing date from field {:field=>"wlsTimestamp", :value=>"Mar 9, 2014 2:57:33 PM CST", :exception=>"Cannot parse \"Mar 9, 2014 2:57:33 PM CST\": Illegal instant due to time zone offset transition (America/Chicago)", :config_parsers=>"MMM d, yyyy H:mm:ss aa zzz", :config_locale=>"default=en_US", :level=>:warn}

Why "Mar 9, 2014 2:57:33 PM CST" is a **illegal** insant?

## Analysis
### "Date Format Pattern" of WebLogic Server
The default patter is "MMM d, yyyy h:mm:ss a z", based on "Date and Time Patterns" of [java.text.SimpleDateFormat](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html), the "China Standard Time"(+8000) will be presented as "CST".

### Three-letter Time Zone
From javadoc of [java.util.Timezone](http://docs.oracle.com/javase/7/docs/api/java/util/TimeZone.html), it was said that:
> For compatibility with JDK 1.1.x, some other three-letter time zone IDs (such as "PST", "CTT", "AST") are also supported. However, their use is deprecated because the same abbreviation is often used for multiple time zones (for example, "CST" could be U.S. "Central Standard Time" and "China Standard Time"), and the Java platform can then only recognize one of them.

That's the root of this issue. Because the [joda-time](http://www.joda.org/joda-time/timezones.html) will recognize "CST" as "Central Standard Time"(-6000).

###  Daylight Saving Time DST
Since zone CST uses DST, according the [clock turning](http://www.timeanddate.com/time/change/usa/chicago?year=2014), "Mar 9, 2014 2:57:33 PM CST" indeed is **illegal**.

## Action
### Action 1: WebLogic Server Setting
Set the "Date Format Pattern" property of logging setting for each WebLogic Server to "yyyy-MM-dd hh:mm:ss Z", no more mis-recognization now.

### Action 2: Replace "CST" to "+8000" for existing log file
Should use [gsub](https://www.elastic.co/guide/en/logstash/current/plugins-filters-mutate.html#plugins-filters-mutate-gsub) setting of the `mutate` filter of logstash.

## Other Information about Timezone
* http://www.minaret.biz/tips/timezone.html
* http://my.oschina.net/huawu/blog/4646
* http://www.timeanddate.com/time/zones/cst
* http://www.timeanddate.com/time/zones/cst-china
* http://www.joda.org/joda-time/timezones.html
* http://kibana.logstash.es/content/logstash/plugins/filter/date.html
