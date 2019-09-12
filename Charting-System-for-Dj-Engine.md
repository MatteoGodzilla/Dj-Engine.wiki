# Charting system

Dj-Engine uses a special text format for its charts, but it's very simple to understand.

Everything is written in a plain text file.
Dj-Engine divides every Note/Event in lines and then generates what is written in that line, based on what it's written.


_Note:_ Every letter can be Uppercase or Lowercase. Dj-Engine accepts both ways.


The main format is
```
Category (space) Specific-Type (space) Time
```

where category must be one of the following:
* T (tap notes)
* C (crossfade changes)
* S (scratch zones and scratch notes)
* E (euphoria start/end)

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


I hope this wiki page was useful to charters
Have Fun
~MatteoGodzilla

