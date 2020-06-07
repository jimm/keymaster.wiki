> A wandering minstrel I -  
> A thing of threads and patches,  
> Of ballads, songs and snatches,  
> And dreamy lullaby!  
>
> -- Sir William Gilbert, _The Mikado_

When a patch is started it becomes the _current patch_. Each connection is
started (see below) and passed the patch's start bytes to send to its output
instrument. When a patch is stopped, each connection is stopped and passed
the stop bytes to send to its output.

## Start

When a patch is started, two things happen. First its start bytes, if any,
are sent to the all of this patch's output instruments as-is. In particular,
status bytes' channels are not changed. Second, each connection in the patch
is started (described below).

## Stop

When a patch is stopped, two things happen. First each connection in the
patch is stopped (described below). Second its stop bytes, if any, are sent
to the all of this patch's output instruments as-is.ach As with the start
message, status bytes' channels are not changed.

# Connections

Connections have an input instrument and (optional) input channel, output
instrument and (optional) channel, and the following optional values:

- Program bank numbers
- Program change number
- Keyboard zone (low/high keys stored as a Ruby Range object)
- Transpose
- Sysex filter on/off (on by default, that is sysex messages are filtered)
- Controller mappings

If the input instrument's channel is not specified then all input from that
instrument is run through the connection. If the channel is specified then
any incoming MIDI bytes on other channels are ignored.

## Start

When a connection is started:

- Bank and program change messages, if defined, are sent to the output
  instrument, but _only_ if the output instrument has a defined output
  channel number (not "all"). That's because bank and program change
  messages are channel messages so we need to know what channel to send them
  on.

- The connection is attached to its input instrument.

## Stop

When a connection is stopped:

- The connection is detatched from its input instrument.

# Processing Incoming MIDI Data

While the current patch is running, MIDI data that comes in from an
instrument causes these things happen:

- The data is sent to the instrument's triggers. Each trigger looks at the
  data and decides if it should act.

- If the data is a note on message or a sustain pedal "on" controller
  message, the instrument remembers what connections it is currently
  targeting.

- If the data is a note off message or sustain pedal "off" message, the
  instrument looks up the connections that were targeted for the earlier
  note on or sustain pedal "on" message and send the data to those
  connections. This ensures that note on/off and sustain on/off messages are
  always sent to the same connections, even if the patch has changed in the
  mean time.

- The data is then sent to each of the connections connected to the
  instrument (or, in the case of a note off, the connections that the note
  on used).

An input instrument can be used by more than one connection. Each connection
can modify the data separately and send it to a different MIDI instrument:

- Channel messages (note on, note off, polyphonic pressure, controller,
  program change, channel pressure, and pitch bend) are ignored if they are
  not on the input instrument's selected channel for that connection. If no
  input channel is specified by a connection (the input channel "all"), then
  all incoming data is accepted.

- Note-type messages (note on, note off, and polyphonic pressure) are
  transposed.

- Channel messages have their channel changed to the output instrument's
  selected channel, unless it is "all" in which case the channel remains
  unchanged.

- The resulting MIDI messages are sent to the output instrument.
