_Note: This page is currently considered to be a draft pending feedback and review._

| Component           | Category | Dependencies
| ------------------  | -------- | ------------
| Jasper Core         | Core     | ALSA, Python 2 with [requests](https://pypi.python.org/pypi/requests/). argparse, PyYAML, pip, PyAudio, APScheduler, [mock](https://pypi.python.org/pypi/mock), MySQL (python-mysqldb)
| Pocketspinx STT     | STT      | [Pocketsphinx](https://github.com/cmusphinx/pocketsphinx), [CMUCLMTK](http://sourceforge.net/projects/cmusphinx/files/cmuclmtk/), [Phonetisaurus & g014b2b.fst](https://code.google.com/p/phonetisaurus/downloads/list)
| Google STT          | STT      | Google Translate API Key
| AT&T STT            | STT      | AT&T API App [Key/Secret](http://developer.att.com/apis/speech)
| Espeak TTS          | TTS      | [eSpeak text to speech](http://espeak.sourceforge.net/)
| Festival TTS        | TTS      | [Festival Speech Synthesis System](http://www.cstr.ed.ac.uk/projects/festival/)
| SVox Pico TTS       | TTS      | [SVOX Pico Text-to-Speech](https://github.com/rhdunn/svox)
| MacOS X TTS         | TTS      | `say`/`afplay` commands on [Mac OS X](https://www.apple.com/osx/)
| Google TTS          | TTS      | [gTTS](https://pypi.python.org/pypi/gTTS/1.0.2), [pymad](http://spacepants.org/src/pymad/)
| HN                  | Modules  | [BeautifulSoup4](http://www.crummy.com/software/BeautifulSoup/), [semantic](https://pypi.python.org/pypi/semantic/)
| Birthday            | Modules  | [facebook-sdk](https://pypi.python.org/pypi/facebook-sdk)
| Notifications       | Modules  | [facebook-sdk](https://pypi.python.org/pypi/facebook-sdk)
| Weather             | Modules  | [feedparser](https://pypi.python.org/pypi/feedparser), [semantic](https://pypi.python.org/pypi/semantic/)
| News                | Modules  | [feedparser](https://pypi.python.org/pypi/feedparser), [semantic](https://pypi.python.org/pypi/semantic/)
| Gmail               | Modules  | [dateutil](https://pypi.python.org/pypi/python-dateutil)
| Time                | Modules  | [semantic](https://pypi.python.org/pypi/semantic/)
| MPDControl          | Modules  | [python-mpd](https://pypi.python.org/pypi/python-mpd/)
| mood                | Modules  | Weather Underground API, USA Today API
| TV                  | Modules  | [cec] (https://pypi.python.org/pypi/cec/0.2.3), libcec-dev
| movie               | Modules  | Rotten Tomatoes API, sqlite3, Plex DB file 