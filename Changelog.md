###  12/3/2016

* deleted meetupDataSum.py - superseded by meetupSpeakerWide.py
* renamed the output files meetupSingleMulti.csv & meetupSingleSum.csv to SingleSpeaker.csv & MultipleSpeakers.csv so as to better reflect their nature
* beautified the files to meet the style conventions of PEP 8 (for the most part)
* meetupDataGrab.py: altered the print statement to make it compatible with Python3
* meetupDataGrab.py: the encoding of the columns was explicitly set to utf-8 but the default behavior for Pandas under Python2 is to encode in ‘ascii’ - it was changed to output in ‘utf-8’
* meetupDataGrab.py: kept pandas from outputting the unused index column
* meetupDataGrab.py: removed the objects df & dfList as they were unnecessary
* added progress indicators
* switched from urllib to requests since it’s Python-version agnostic
* in addition to the current csv, it also prints a template of the notated csv file
* it now reads the list of meetup groups from a list
* increased the amount of events returned from 20 to however many exist in the specified timeframe
* added notationBot.py to do a first pass at the annotation process using pronouns