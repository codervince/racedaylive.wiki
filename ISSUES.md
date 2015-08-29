
race_latest.py", line 157, in parse_race
	    '//span[@class="bold"]/text()').extract()[0]
	exceptions.IndexError: list index out of range
2015-08-30 01:40:39+0200 [race] DEBUG: Crawled (200) <GET http://racing.hkjc.com/racing/Info/Meeting/RaceCard/English/Local/20150712/ST/10> (referer: http://www.hkjc.com/english/racing/display_sectionaltime.asp?RaceDate=12/07/2015&Raceno=10&All=0)
2015-08-30 01:40:39+0200 [race] ERROR: Spider error processing <GET http://racing.hkjc.com/racing/Info/Meeting/RaceCard/English/Local/20150712/ST/10>
	Traceback (most recent call last):
	  File "/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/twisted/internet/base.py", line 824, in runUntilCurrent
	    call.func(*call.args, **call.kw)
	  File "/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/twisted/internet/task.py", line 638, in _tick
	    taskObj._oneWorkUnit()
	  File "/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/twisted/internet/task.py", line 484, in _oneWorkUnit
	    result = next(self._iterator)
	  File "/Library/Python/2.7/site-packages/scrapy/utils/defer.py", line 57, in <genexpr>
	    work = (callable(elem, *args, **named) for elem in iterable)
	--- <exception caught here> ---
	  File "/Library/Python/2.7/site-packages/scrapy/utils/defer.py", line 96, in iter_errback
	    yield next(it)
	  File "/Library/Python/2.7/site-packages/scrapy/contrib/spidermiddleware/offsite.py", line 26, in process_spider_output
	    for x in result:
	  File "/Library/Python/2.7/site-packages/scrapy/contrib/spidermiddleware/referer.py", line 22, in <genexpr>
	    return (_set_referer(r) for r in result or ())
	  File "/Library/Python/2.7/site-packages/scrapy/contrib/spidermiddleware/urllength.py", line 33, in <genexpr>
	    return (r for r in result or () if _filter(r))
	  File "/Library/Python/2.7/site-packages/scrapy/contrib/spidermiddleware/depth.py", line 50, in <genexpr>
	    return (r for r in result or () if _filter(r))
	  File "...racedaylive/racedaylive/spiders/race_latest.py", line 157, in parse_race
	    '//span[@class="bold"]/text()').extract()[0]
	exceptions.IndexError: list index out of range