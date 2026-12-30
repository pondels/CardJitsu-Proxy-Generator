# CardJitsu-Proxy-Generator
A repository for creating proxy cards for Club Penguin's Card jitsu

# Steps to creating your own cards
You will need your own printer, as well as a place to map our your generated cards.
I personally used [proxxied.com](https://proxxied.com/), but you may use whatever you like

In the generate script, there is a way to generate your own sheets of paper, though it's not great and I just used proxxied because they handle formatting for you, but you're welcome to tweak that script if you don't want to go that route.

This package was also made for running on linux, so I am unsure if this will work at all on a windows/mac computer.

### <span style="color:red"><i>NOTE: BECAUSE THIS USES THE SWF FILES RELEASED IN THE ORIGINAL CLUB PENGUIN GAME, THE ART IS VASTLY DIFFERENT THAN THEIR PHYSICAL COUNTERPARTS!</i></span>.

### <span style="color:red"><i>IF YOU ARE WANTING THE ORIGINAL ART RELEASED FOR THE PHYSICAL CARDS, THIS IS NOT GOING TO GIVE YOU THOSE RESULTS!</i></span>

```python
# TO GET STARTED YOU WILL NEED CARGO (used for building rust packages)
#   THIS IS REQUIRED, AS WE UTILIZE A PACKAGE CALLED RUFFLE WHICH EXTRACTS THE ART
#   FROM THE ORIGINAL SWF FILES THAT GET DOWNLOADED
# YOU WILL ALSO NEED PYTHON3 FOR RUNNING THE CARD GENERATION SCRIPT.

# IF YOU HAVE THOSE 2 PACKAGES, YOU WILL THEN BE ABLE TO GENERATE THE ART BY RUNNING
>>> make build

# THIS WILL DOWNLOAD THE ORIGINAL SWF FILES FOR ALL CARDS, STRIP THE ART INTO A PNG
#   AND GENERATE THE CARDS USING THE ART WE EXTRACTED.
# SOME ART WAS PRE-SAVED IN THIS REPOSITORY DUE TO BEING A PHYSICAL EXCLUSIVE OR
#   OTHER REASONS THAT I CANNOT REMEMBER
```

# A good reference point for all released cards
- [CardJitsu.co](https://cardjitsu.co/) documented all of the physical cards, which made my life so much easier for fixing the art on cards missing art.
- [The Club Penguin Fandom](https://clubpenguin.fandom.com/wiki/List_of_Card-Jitsu_sets) has almost all the assets stored on their website as an archive, which is what made this project possible.

#### <span style="color:red"><i>NOTE Stickers for customize your penguin have NOT been made, and will need to be redrawn completely.</i></span>

#### <span style="color:red"><i>I current have no plans to make those at this time.</i></span>
