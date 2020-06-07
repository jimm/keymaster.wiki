> "The time has come," the Walrus said,  
> "To talk of many things:  
> Of shoes - and ships - and sealing wax -  
> Of cabbages - and kings -  
> And why the sea is boiling hot -  
> And whether pigs have wings."
> 
> -- Lewis Carroll, _Through the Looking-Glass_

This section describes the things that make up a KeyMaster project:
instruments, songs, patches, connections, triggers, messages, and set lists.

# Instruments

An _instrument_ represents either a MIDI input coming from a controller such
as a keyboard into KeyMaster or a MIDI output going from KeyMaster to a
synth, drum machine, or other device. Each instrument specifies which MIDI
port it uses by name and may have a display name that is different than the
port name.

# Songs

A _song_ is a named list of patches that allow you to control your MIDI
setup. A song can have any number of patches. You can step forward and
backward through the patches in a song using the GUI movement keys or
triggers.

When a song becomes the current song, its first patch is made the current
patch.

# Patches

A _patch_ is a named collection of connections that can modify the MIDI
data. The simplest connection connects one MIDI input device directly to
another on a single channel. See [[Patches]] for much more detail about how
patches work.

## Start and Stop Bytes

A patch also has optional _start bytes_ and _stop bytes_. These MIDI
messages can contain any MIDI data such as patch changes, volume controller
settings, note on or off messages (for those looong drones), and System
Exclusive messages. The start bytes are sent to all outputs used within a
patch when the patch is entered, and the stop bytes are sent to the same
outputs when the patch is exited.

# Connections

A _connection_ connects an input instrument to an output instrument. Both
can either use all channels or one specific channel, which may be different
for the input and the output. If an input uses one channel then all other
incoming data on that channel is ignored _for this connection only_. That
input's other channels may be used by other connections in the same patch.

When talking about the "notes" that a connection modifies, this means all
MIDI messages that have note values: note on, note off, and polyphonic
pressure.

If an output uses one channel then all MIDI messages that come from the
input, unless they are filtered out by the connection, are changed to go out
on the output channel no matter what the input channel was. If an output
uses all channels then the input's messages's channels are unchanged when
they are sent to the output.

Here are a few examples.

All channels, both input and output
- input: all channels
- output: all channels
- input message comes in on channel 3, it will be sent out on channel 3

One channel for input, all channels for output:
- input: channel 3
- output: all channels
- any input message coming in on channel 3 is sent out to the output on
  channel 3 (unless it is otherwise filtered out by the connection) because
  the channel is unchanged by the output
- any input message on any other channel is not sent to this output

One channel for input, one channel for output:
- input: channel 3
- output: channel 4
- any input message coming in on channel 3 is sent out to the output on
  channel 4 (unless it is otherwise filtered out by the connection)
- any input message on any other channel is not sent to this output

All channels for input, one channel for output:
- input: all channels
- output: channel 4
- any input message on any channel is sent to the output on channel 4
  (unless otherwise filtered out first)

## Program Changes

A connection can optionally send bank numbers and a program change to its
output instrument's channel. If a bank is specified, first the bank change
(MSB first, then LSB) is sent then the program change.

## Zones

A connection can optionally specify a _zone_: a range of keys outside of
which all MIDI data will be ignored. Since a patch can contain multiple
connections, this lets you split and layer your controllers, sending some
notes to some synths but not others, doubling up outputs in the same zone,
or even overlapping zones.

## Transposes

A connection can transpose all notes by a fixed value. If a transposition
would cause a note number to be out of range (lower than 0 or higher than
127), then the value is wrapped around --- a note transposed up to 128
becomes note number 0 (C -1), for example.

## Controller Mapping

A connection can modify controller messages by filtering them out, limiting
them to min/max values, or translating them to a completely different
controller number.

## System Exclusive Messages

Connections filter out sysex messages by default, but can be told to pass
them through from the connection's input to its output.

# Set Lists

A _set list_ is a list of songs. A song can appear in more than one set
list. One special set list called "All Songs" contains the list of all
songs in alphabetical order.

# Named Messages

A _named message_ is an array of MIDI bytes with a name. Named messages can
be sent via triggers (see below).

Named messages are sent to all output instruments. The MIDI bytes are sent
from KeyMaster with channels unchanged. If a named message contains
channel messages then the receiver will of course ignore all except those on
the channels it's configured to receive.

Note: the word "message" as used in the previous sections on this page refer
to the MIDI bytes coming from your instruments or being sent to the output
instruments. The phrase "named message" refers to one of these things we're
talking about here.

# Triggers

A _trigger_ looks for a particular "trigger input" and performs some action
when it is seen.

Trigger Inputs:
- Key press
- Incoming MIDI message from a paticular input instrument

A sigle trigger may respond separately to both a key press and a MIDI
message.

Trigger Actions:
- Move to next or previous song or patch
- Send a MIDI panic message
- Send a "super-panic": a MIDI panic message plus note-off messages for
  every note on every MIDI channel
- Send a named message
