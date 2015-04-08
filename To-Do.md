# **To Do:**

**Speech recognition**
  - use sphinx for passive and a to be determined third party for active 

**Global mood**
  - use "mood.py" module to set a daily global mood variable
  - mood variable is referenced in other modules to determine if responses should be witty, sarcastic, rude, or normal

**Branding**
  - change all "jasper" references to "nikita"

**Order modules**
  - change module order to most used first

**Voice**
  - find more realistic voice engine 

**Missed response**
  - put "sorry I missed that" phrases in static file grouped by global mood
  - scripts will pull a random phrase from the mood group to avoid repetition

**Raspberry Pi 2 Support**
  - install and compile for Raspberry Pi 2 for more power

**Plex integration**
  - module to control plex
  - install on Kodi image for maximum integration

# **Module updates:**

**TV.py**
- add volume and mute control

**movie.py**
- method to access Plex database remotely
- find movies regardless of genre
- search plex based on movies not watched in last year
- prompt to play movies directly (configure device targets in profile)

**_systemStatus.py_**
- future development
- returns overall system status by checking for problems in centralized logs

# **Completed:**
**Name**
  - change name recognition to include both "nikita" and "nikki"