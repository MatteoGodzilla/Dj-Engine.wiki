# Charting system

Dj-Engine uses a special text format for its charts, but it's very simple to understand.

Everything is written in a plain text file.
Dj-Engine divides every Note/Event in lines and then generates what is written in that line, based on what it's written.


_Note:_ Every token can be all Uppercase or Lowercase. Dj-Engine accepts both ways, but it must be consistent.


The main format is
```
Category (space) Specific-Type (space) Time
```

Example: 
```
T R 2.0
```
In this case, it's a red tap note after 2.0 seconds from the last note/event

where category must be one of the following:
* T (tap notes)
* C (crossfade changes)
* S (scratch zones and scratch notes)
* E (euphoria start/end)
* BPM (added in v0.2)
* SET (added in v0.2)

### Tap Notes
Specific-Type for Tap notes must be one of these:
* R (red)
* G (green)
* B (blue) 

### Crossfade changes
Specific-Type for Crossfade changes must be:
* C (center)
* G (move to the left / move to only green)
* B (move to the right / move to only blue)

### Scratch 
For Scratch notes and Scratch zones it becomes a little trickier.
The format becomes:

```
Category (space) Lane (space) Specific-type (space) Time
```
Because in total there are 10 different types of scratches.

Lane must be:
* G (green lane)
* B (blue lane)

And Specific-type must be one of the following:
* S (start scratch zone)
* E (end scratch zone)
* A (any direction)
* U (up direction)
* D (down direction)

# Version 0.2 
### BPM Token
The BPM token defines a change in Bpm at a moment in time.

The format is :
```
BPM (space) Time (space) Value
```

### SET token
The SET token is used to set internal flags to parse the file correctly.

Accepted Tokens:
* TIME [RES/ABS] : Defines if the time data is relative to the note prior or absolute (seconds after start). The default value is RES


I hope this wiki page was useful to charters
Have Fun

~MatteoGodzilla

