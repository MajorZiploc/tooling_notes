# Working in App

NOTE: can search keyboard shortcuts in Settings tab

space -- toggle play
fn + <left_arrow> -- back to beginning
fn + <right_arrow> -- back to ending
l -- toggle looping -- based on beginning and ending market of loops
gain -- to make a track louder or quieter -- in Action Panel to left
volume -- adjust in left_panel or in right sub panel of track_viewport
r -- record
w -- jump back to selected clips or start
  double click to go to start if you have selected clips
{ } -- jump to begin and end marker

timeline: -- usually works in empty spaces and sometimes on tracks/clips
  drag to pane
  option+drag/click to move cursor
  right_click-drag to zoom in and out

resize tracks:
  handle pops up when you hover over bottom of a track
    click and drag -- resize single track
    shift - click and drag -- resize all track

(bottom right of track_viewport)
n -- zoom to fit screen
shift-n -- zoom to selection to fit screen
f5 -- zoom horizontal
f6 -- zoom vertical
up_arrow and down_arrow also zoom
  hold shift for 5x
  hold cmd to only zoom vertically
cmd-option-drag -- box select an area to fit your screen to
  cmd-option-click to unzoom by the steps your zoom in

option-m -- render clip / merge multiple clips / flatten FXs on clip so that its just a clip with the FXs applied dirty

d -- duplicate clip
b -- toggles right panel

select clip by clicking clip header -- select multiple by holding down command
box select -- alt/option + drag
escape -- clears selection

delete clips by selecting and pressing delete

trim clip -- the hollow arrows on both sides of header of a clip
slip -- the full arrows on both sides of header of a clip
fade -- right below trim clip hollow arrows
  left_panel has options to control the tween style (or right click the fade handle)
pitch_fade -- right click the fade handle

reverse a clip -- right click the clip and select reverse -- doesnt work on midi clips. you have to mirror
mirror -- TOOD: takes notes on midi mirroring once you get to midi editing video

complete piece level (dbs) at bottom right

loop tool -- header of clip -- makes hollow arrow for trim clip actually repeat the track instead as you drag it out

name track -- left_panel

adjust wave scale of an audio clip
  click wave next to Z at bottom_right of tracks panel
    right_click it to change the zoom scale

## Plugin / Effects (instruments as well)

order matters -- you can drag them to change the order

f -- toggle enabled when plugin is selected -- in left_panel bar aswell

### add Plugin
drag the gray '+' button at the top rightish to your track and select step clip next to the red '+' button

### delete Plugin
select by clicking plugin and press delete

## Loops

i -- set beginning marker
o -- set ending marker
l -- toggle or activate looped playback over the marked -- toggle looping
a -- sets begin and end marker around selected clips

## Click track

top bar Click tab
Click - C -- toggle click sound

tempo of click based on BPM at bottom of app
changing BPM changes the BPM of all tracks so it will slow or speed up things (if auto tempo is enabled)
  auto tempo is good to remember for when you change BPM and want tracks to auto adjust
  in Action Panel to left
  WARN: undo/redo doesnt repect auto tempo for markers

## Snap

top of bar snap
Snap to Grid - Q -- toggles
NOTE: the more zoomed in the more fine grain the snap increment is

# Step Sequencing

## use micro sampler -- on a track (multi sampler) -- waveform plugin

### create your custom keyboard sounds mapped to keys

drag another clips with the file tool in the middle of top bar ontop the microsampler
in the microsampler
  right click each clip and quick zone it
    NOTE: you can also manually zone or edit the quick zone in the zones tab

### create the step clip
right click in track and select step clip
  NOTE: OR drag the red '+' button at the top rightish to your track and select step clip
double clip the step clip and fill in the matrix the notes you want and where
adjust velocity of notes by clicking the 'V' at the top left of the step clip

# Exporting
(top_bar) File -> Export

Useful Settings:
Source
  Range: Marked Region -- begin and end markers

Export can be found in right_panel: Files -> Project Files(in square_with_cut_icon)

# right_panel: Files -> Project Files(in square with cut icon)

can bookmark folder (favorite): nav to folder, click square_with_cut_icon, click 'Bookmark current folder'

# audio clips

## effects -- FX in middle of clip top_bar

### volume/gain curves - easy way to bump or lower volume in areas that need it -- Add clip efect -> Volume -> Volume
double click (or option-click) to add breakpoints to break the curve up to isolate areas that need diff curves
NOTE: can create a step by:
  1. create breakpoints
  2. hold cmd, select both breakpoint and drag up or down
  3. to adjust after releaseing, dont hold cmd anymore

# Midi

## recording tips
action: merge mode -- will merge recordings together as you progressively build up the track
  to break the piece for a single instrument down into pieces to make easier to play

### quantise -- prior to play (input quantise)
left_panel -- will quantise notes after playing -- can be useful for making drum beats or tight rhythm
  can remove awkward empty space

### quantise -- after the fact
useful for bulk editing notes to do things like fix timing of notes to land on the closest beat
  select the notes you want to do the action on

## misc
can mute notes while selecting/dragging them -- click the volume icon in the midi toolbar top of the clip

grab end of a note and move it to change the length of the note

to select all of a specific note (say C4) -- hold down command and click C4 on the keyboard left of the clip

can adjust attack and such of notes by selecting the note and adjusting in the left_panel things like: Pitch, Velocity, Start Time, End Time, etc...

## Midi Editor -- very good for editing complex pieces with many midi tracks
double click the top bar of the midi clip to open the midi editor
it can do all the same stuff as not using it
big diffs are:
  can make it its own window
  can edit multiple midi clips overlapping on different tracks at the same time
    select which you want to edit on the right side
  toolbar goes to the bottom instead of the top

## pencil tool -- drawing in midi notes
click and drag left and right adjusts note length respecting snapping
click and drag up and down adjusts velocity

## eraser tool -- deleting midi notes
click a midi note or click and drag to delete notes your cursor goes over

## line tool
can be used to draw in a step series of notes

## color groups
notes can be color coated so that the job of notes is easier to understand -- just select the notes you want to recolor and set the color

## Timestretching

### full clip stretching
hold down option/alt and drag on hollow arrow on a clip
NOTE: Stretch mode matters alot (not applicable to Midi clips)
  Elastic (Pro) is likely what you want
  found on left_panel actions

### partial clip stretching

#### effects -- FX in middle of clip top_bar
add effect -> Time/Pitch -> Warp Time
add points by clicking the black_pipe (layer) up top the clip
drag a point to cause stretching between 2 points
right click a point to be able to remove all markers
NOTE: point=marker
NOTE: right click the layer in order to remove the layer -- could have multiple layers of FX

## Sounds - instrument plugins

### Attracktive -- main waveform / tracktion plugin that has tons of sounds
-- can also get a good deal on first register of waveform for a given email for $10

Boorish Bass: playing a note immediately cuts off the last note

### C major Pro 54

horror/omnious
  Clangorous Bells
sci fi
  PWM Sweep
  LongOctaveBass
  Hammer Lead
retro
  Precussive Organ
  Oboe
  Dumpy 3
heavenly
  Far Away
  Slow Strings

ambient sounds
  Transmitter
  Tune X
  Darkener

horror ambient sounds
  GT5

punching strings
  Plucking with Brass

bomb dropping
  Round and round
  Bombs dropping

bat
  Zwitscher

retro ghosts
  Echo-Repeat

rain
  Rain


# Workflows

chop clip into 2
  position cursor where you want to chop and press '/'
  NOTE: can use actual cursor or white line cursor -- white line cursor is only respected if actual cursor isnt on the clip

merge multiple clips
  select all clips
    option+m
