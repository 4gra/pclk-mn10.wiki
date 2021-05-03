## Currently-known commands

As they're discovered, simple commands are being added to the [command list](https://github.com/4gra/pclk-mn10/blob/master/commands.json) as used by the control tool.

## Discovery/understanding

The PCLK-MN10 doesn't seem to generate its own messages; it just passes on (and, who knows, might modify) the messages passed to/from the attached device.

The attached device accepts commands, and gives responses to (almost?) everything that's passed in.  It also generates unsolicited responses which are buffered (somewhere) and can be retrieved periodically.  They seem to be delivered in order; solicited replies are often buried amidst a small avalanche of other messages if other things have been happening.

There are two types of error response: `0e` and `0f`.  These seem to correspond roughly to "shan't" and "what?", i.e. impossible vs. invalid commands.

It seems clear that not all the data uses whole bytes (device volume seems to occupy 5 bits, and I'm suspicious that subsystem addresses are 4 bit).  I hope not everything will need to be replaced with binary readouts since we can see, e.g. obvious decimal time values occupying whole bytes.

I have no idea why certain values are so odd.  Why `0x60` and `0x12` for device addresses?  I'd be suspicious I was reading the bits backwards, if it weren't for the volume increments and ASCII values.  It transpires that neither the PCLK nor the MD595 seem to care what is sent in that byte, nor does is seem to affect the reply (in some / all cases?) - this is just what M-Crew chooses to send. 


## Common information

All messages in _and_ out seem to start with a length (OUT lengths 4-6, IN lengths 4?-28 seen in the wild).  Byte #2 is always 0x00 so far as I've found.

...apart from three 3-byte outliers with no length prefix, which I captured and one of which I am using:

    [0x00,0x60,0x00] <- this is the 'on' sequence
    [0x00,0x60,0x12] <- dunno, but usual reply is "[0x00,0x60,0x13,0x01,0x00]"
    [0x00,0x60,0x02] <- dunno, and seems to be amongst the last commands send by M-Crew on shutdown.

...trying these commands with a [0x03] prefix fails.  My guess is that these commands - in fact possibly the first three bytes of every command - communicate directly with the PCLK device rather than being passed through to the hifi device.  (I also note that fiddling with the "00 60 ??" commands can leave the device unresponsive until the PCLK is replugged).

## Outbound (host -> device) messages

All outbound commands seem to be encapsulated in a single USB message.  Some examples scraped from the USB logs:

                 power on: 00 06 00
      power off (standby): 04 00 60 c0 2f
       set source to 'CD': 07 00 60 c0 50 02 ff 00
       set source to 'MD': 07 00 60 c0 50 04 ff 00
                  play CD: 04 00 60 90 00

Structure (excluding the three-byte signals which I assume to be interpreted by the PCLK):

    byte 1: length in bytes (excluding this one!)
    byte 2: always zeros
    byte 3: address (where "60" seems to be the remote device).
    -- my theory is that bytes 1-3 are interpreted by the PCLK device, and the remainder by the attached Hifi.
    byte 4: subsystem (c0: amp, c1: tuner, 90: CD, b0: MD, ...)
    byte 5: command
    byte 6+: parameters (optional; noting commonalities in commands between e.g. CD & MD)

I assume the source codes to be device-specific but also largely the same between devices given that there appears to be (a) some commonality between serial commands and IR remote control commands and (b) a high degree of commonality between the IR remote commands in various models of hifi device.


## Inbound (device -> host) messages

Inbound messages look to be similar in structure.  "Solicited" command replies are clearer:

    byte 1: length in bytes (excluding this one!)
    byte 2: always zeros
    byte 3: address / something else? (I see "10", "12" and "18", meaning of this is unclear, see below...)
    byte 4: subsystem ID + 0x08?  Not 100% sure
    byte 5: command ID, reply ID, or error flag
    byte 6+: payload.

 - It looks as if the messages of length 4, 0x0d, 0x14 are returned in some sort of loose rotation and are to some variable extent queued for the next read.
 - It looks as if the messages of length 5 and 0x0e are returned during and after a change (in one case volume) has been made.
 - Replies length 5, byte 5 `0x0e` or `0x0f`, are error responses to my invalid / impossible commands.

There are probably only a few 'types' of message as an analysis of nearly an hour's logging shows, assuming a similar hierarchical approach to inbound messages exists:

    count | bytes 2-4
    ------+-------------
        2 | 00 10 cf
        4 | 00 10 c0
        4 | 00 12 cf
        4 | 00 12 c0
       22 | 00 12 c2
       52 | 00 18 90
       59 | 00 18 a4
       61 | 00 18 cf
       62 | 00 18 cb
      100 | 00 18 b0
      121 | 00 18 03
      286 | 00 18 c8 - replies to hifi device commands
      298 | 00 18 c9 - replies to tuner commands
      458 | 00 10 98 - replies to CD commands
     2393 | 00 12 b8 - replies to MD commands
     3180 | 00 18 ca

### Length 4

Seen occasionally from libusb use in response to on/off/nop commands, e.g.

    04 00 10 98 d8

 and _very_ frequently in the captures, e.g.

    04 00 18 cb f0
    04 00 18 c8 f0
    04 00 18 c8 2e
    04 00 12 c2 d2
    04 00 18 cf f0
    04 00 10 98 f0
    04 00 18 ca f0
    04 00 18 c9 f0
    04 00 12 c2 d2
    04 00 18 cb f0
    04 00 18 c8 f0
    04 00 18 c8 2e
    04 00 12 b8 f0
    04 00 12 c2 d2
    04 00 18 b0 e0
    04 00 18 90 e0
    04 00 60 c0 6a

There's definitely some state but by and large these seem to correspond to outbound commands.  The command byte is usually the same, note the increment of the subsystem ID (which makes me wonder if this should be interpreted as 5 bits rather than 4).

    >> 04 00 60 b0 e0
     < 14 00 12 b8 e0 31 00 33 38 00 00 00 31 33 38 00 32 32 00 a3 00

### Length 5

Usually just like 4-byte commands, but with parameters.

    # vol min->min
    < 05 00 18 cf c0 00
    < 05 00 18 a4 c0 00

This pair seem to be sent even on a "nop" volume change (I need to double-check this...).

    # vol 1->min
    < 05 00 18 c8 c7 00
    # vol min->1
    < 05 00 18 c8 c7 08
    # vol 1->2
    < 05 00 18 c8 c7 10
    # vol max->30
    < 05 00 18 c8 c7 f0
    # vol 30->max
    < 05 00 18 c8 c7 f8

No prizes for guessing this encodes volume level updates.  Weird that they don't appear any other time - there must be a way of requesting this information.


These match the outgoing volume commands, e.g.:

    >> 05 00 60 c0 c8 18
    <  05 00 18 c8 c7 18

sets the volume to "3".

### ID 0x54

In response to MD queries:

    >> 06 00 60 b0 54 00 01
    <  09 00 12 b8 54 00 01 00 01 17

Contain MD time remaining and possibly some other status:

    byte 1: (standard) length in bytes
    byte 2: (standard) always zeros
    byte 3: 12 (standard) reply address
    byte 4: b8 (standard) MD subsystem reply
    byte 5: 54 (command ID)
    byte 6-8: unknown 
    byte 9: minutes remaining
    byte 10: seconds remaining

#### "C0 50" / "C8 70" input selection / status

These trigger lots of messages in response but the direct reply looks like:

    >> 07 00 60 c0 50 08 ff 00
     < 08 00 18 c8 70 08 fe 03 00

Even a simple command like this contains a few mysteries:

    byte 1: (standard) length in bytes
    byte 2: (standard) always zeros
    byte 3: 18 (standard?) reply address
    byte 4: c8 (standard) hifi subsystem reply
    byte 5: 70 (clearly not the command ID but most of the bytes of it...)
    byte 6: confirmation that the input ID has changed (in this case to OPTICAL)
    byte 7: always 0xfe, why?
    byte 8: high bits seem to change, but always '01' if no change
    byte 9: guard / padding

### Some length 13 (0x0d) messages...

#### "0xca" AKA 'timestamp'

returned from a periodic read, usually followed by a "0x14"-length message.

    < 0d 00 18 ca 63 01 ff ff ff ff 15 2a 26 06 
    < 0d 00 18 ca 63 01 ff ff ff ff 15 2a 27 06
    # ll zz 1? ?? ?? ?? [ff ...   ] HH MM SS 0?

#### "0xc9" aka 'not time'

    < 0d 00 18 c9 e0 00 20 31 20 39 39 2e 35 30 # radio preset?
    < 0d 00 18 c9 e0 00 00 00 20 20 20 20 20 20 # all spaces :|
    < 0d 00 18 ca 63 01 ff ff ff ff 17 01 37 00 # cd tracks perhaps?

Some of these are identifiably radio presets:

    < 0d 00 18 c9 e0 00 20 31 20 39 39 2e 35 30
    <                       1     9  9  .  5  0
    < 0d 00 18 c9 e0 00 20 37 20 38 37 2e 35 30
    <                       7     8  7  .  5  0
    # ll zz 1? ?? ?? zz preset [frequency MHz ]

### (Length 0x0e / 14) "0x03 0xe0"

These appear singly or in pairs only very occasionally following (blocks of) changes.  Changing volume level to/from any value, any number of times in one read, can produce one of:

    < 0e 00 18 03 e0 00 01 08 00 ff f0 ff ff ff ff
    < 0e 00 18 03 e0 00 01 08 00 ff ff ff ff ff ff

These are the only two forms I've seen of this message regardless of device state.  I'm suspicious that these are continuations of other outgoing messages.

### Length 0x12 / 18 "0xe0"

Returned frequently in response to state changes in bundles with 0x05, 0x16 and 0x0e.  These seem to hold the most 'state'.

    <  05 00 18 c8 c7 10 
    # Matches the selected input, "OPTICAL IN"; the digit (32=2) is the current volume (as a string)
    <  12 00 18 c8 e0 4f 50 54 49 43 41 4c 20 49 4e 32 00 00 00
    #                  O  P  T  I  C  A  L     I  N  2

    # other clear input mode examples (with volumes):
    <  12 00 18 c8 e0 41 4e 41 4c 4f 47 20 49 4e 00 31 34 00 00
    #                  A  N  A  L  O  G     I  N     1  4      
    <  12 00 18 c8 e0 54 55 4e 45 52 00 00 00 00 00 31 34 00 00
    #                  T  U  N  E  R                 1  4      
    < 1 2 00 18 c8 e0 54 41 50 45 00 00 00 00 00 00 37 00 00 00
    #                  T  A  P  E                    7 

    # this one is clearly a display update: "VOLUME   2"
    < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 20 32 00 00 00 00
    < 0e 00 18 03 e0 00 01 08 00 ff f0 ff ff ff ff
    < 0e 00 18 03 e0 00 01 08 00 ff ff ff ff ff ff

    # Some other unknown 0x12s; where byte three is '10' I think we can 
    #  assume some of these to be 'second pages'.

    < 12 01 10 01 ff 00 00 40 4c 05 34 00 00 01 01 02

And a response to (something) which contains a recognisable string...

    < 12 00 18 c8 6a 44 48 43 2d 4d 44 35 39 35 00 00
    # .. .. .. ..  j  D  H  C  -  M  D  5  9  5 .. ..  # hey that's my hifi!



### Length 0x14 / 20  

Returned once per second following a timestamp response.

length 0x17, message 0xe0 look like more time/display updates, be it playback or totals - from 0x98, the minidisc unit:

    < 17 00 10 98 e0 31 00 37 00 00 00 00 00 00 00 20 20 32 00 35 39 00 03 00
    <                 1     7                             2     5  9         
    < 17 00 10 98 e0 31 00 37 00 00 00 00 00 00 00 20 20 33 00 30 30 00 03 00
    <                 1     7                             3     0  0         
    < 17 00 10 98 e0 31 00 37 00 00 00 00 00 00 00 20 20 33 00 30 31 00 03 00
    <                 1     7                             3     0  1         
    [...]

length 0x14, message 0xe2 are clock times (from 0xca, probably the amp)

    < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 06 32 31 00 34 32 ff
    <                                               2  1     4  2   
    < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 06 32 31 01 34 32 ff
    <                                               2  1     4  2   
    [...and at one minute past midnight...]
    < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 01 00 30 00 00 31 ff
    # .. .. .. .. .. ..                         .. ..  0 .. ..  1 ..
    < 0d 00 18 ca 63 01 ff ff ff ff 00 01 01 01
    # .. .. .. ..  c .. .. .. .. .. .. .. .. ..
    < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 01 00 30 02 00 31 ff
    # .. .. .. .. .. ..                         .. ..  0 .. ..  1 ..

Not certain what the alternating 00 / 01 (or 00 / 02) is - virtual "colons" perhaps.  The choice of 1 or 2 as nonzero value is also uncertain, and seems to change regularly.

### Length 0x16 / 22

These are generated in response to incoming remote _or_ local button codes, seemingly regardless of whether they have an effect or not.  It looks as if they inform the link of display updates, but it's not clear what form the non-visible updates take:

    # Miscellaneous button presses (a single button press can generate all of these)
    < 16 00 18 c8 c1 00 00 00 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    < 16 00 18 cb c1 00 00 00 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    < 16 00 18 ca c1 00 00 00 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    < 16 00 18 c9 c1 00 00 00 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00

    # Successive volume-down commands
    < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 31 33 00 00 00 00
    < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 31 32 00 00 00 00
    < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 31 31 00 00 00 00
    < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 31 30 00 00 00 00
    # ll zz 18 c? c1 [code??   ]  V  O  L  U  M  E        N  N [ zeroes  ]

Note the decreasing volume encoded in ASCII (the NN) in the reply.


#### Rotations

These are just an artifact of sending commands repeatedly.  Actually you'll get a timestamp and 0x14 every second if you just read.  A [long 'rotation'](https://gist.github.com/eca6ee5bc86975449f7db170dcef69b1) can be seen here.

###  (length 0x1c) "98 e8"

Returned on insertion of a new CD; contains CD-text amongst other data

    < 1c 00 10 98 e8 00 01 00 80 00 09 01 01 46 6c 79 00 00 00 00 00 00 00 00 00 00 00 00 00
    # ll zz 1?                                F  l  y

It's also returned in a 0x10, 0x98 block of info on hifi startup, along with CD length and track count (not sure what '1' is):

    < 09 00 10 98 da 01 00 00 00 00
    < 09 00 10 98 da 02 00 00 00 00
    < 06 00 10 98 52 00 01
    < 0f 00 10 98 71 00 01 01 01 18 00 4f 3b 17 30 20

    < 1c 00 10 98 e8 00 01 00 00 00 09 01 01 46 69 72 73 74 20 69 6e 20 61 20 6c 69 66 65 74
    #                                         F  i  r  s  t     i  n     a     l  i  f  e  t

    < 17 00 10 98 e0 31 00 32 34 00 00 00 00 00 00 20 37 39 00 35 39 00 03 00
    #                 1     2  4                       7  9     5  9       
    < 0c 00 10 98 c0 01 01 01 60 20 80 00 00
    < 0e 00 10 98 70 00 01 ff ff 10 00 20 08 00 00

#### Longer ...

Lots of longer responses which almost certainly include such data as CD- and MD-text, FM presets, etc.


#### Examples in context:

Making a volume change request, I get a bunch of state outputs:

    >> 04 00 60 c0 c8 30
       .. ..  ` .. ..  0
     < 05 00 18 c8 c7 30
       .. .. .. .. ..  0
     < 12 00 18 c8 e0 4f 50 54 49 43 41 4c 20 49 4e 36 00 00 00
       .. .. .. .. ..  O  P  T  I  C  A  L     I  N  6 .. .. ..
     < 08 00 18 c8 70 08 fe 01 00
       .. .. .. ..  p .. .. .. ..
     < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 20 36 00 00 00 00
       .. .. .. .. .. .. .. .. ..  V  O  L  U  M  E           6 .. .. .. ..

These all have 0xc8 and so seem clear that they're a sort of state 'dump' in response to the volume change command... this doesn't help interpret the specific meanings of '0xe0, 0x70, 0xc1' but the contents are partially revealed by their ASCII codes.

    < 0e 00 18 03 e0 00 01 08 00 ff f0 ff ff ff ff
      .. .. .. .. .. .. .. .. .. .. .. .. .. .. ..
    < 0d 00 18 ca 63 01 ff ff ff ff 00 1a 0a 00
      .. .. .. ..  c .. .. .. .. .. .. .. .. ..
    < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 00 30 00 32 36 ff
      .. .. .. .. .. ..                         .. ..  0 ..  2  6 ..

I'm really suspicious that some of these are continuations of data sent in previous replies above, but I can't tell.  Neither of 0x03, 0xca correspond to outgoing commands of course.

Here's an obvious continuation:

    > 04 00 60 b0 02
    < 04 00 12 b8 02
    < 11 00 12 b8 70 00 01 01 fc 12 00 00 00 13 00 00 02 00
    < 19 00 12 b8 e8 00 01 01 00 01 54 68 65 20 57 68 65 65 6c 73 20 6f 6e 20 74 68
      .. .. .. .. .. .. .. .. .. ..  T  h  e     W  h  e  e  l  s     o  n     t  h
    < 09 00 18 b0 e8 00 01 01 00 02
      .. .. .. .. .. .. .. .. .. ..
    < 14 00 12 b8 e0 31 00 31 00 00 00 00 00 00 00 00 00 00 00 a0 00
    < 0c 00 12 b8 c0 00 01 01 00 d0 30 00 00
    < 0a 00 12 b8 50 00 01 01 00 01 34
    < 11 00 12 b8 70 00 01 01 fc 12 00 02 00 13 00 00 02 00
    < 19 00 12 b8 e8 00 01 01 00 02 65 20 42 75 73 00 00 00 00 00 00 00 00 00 00 00
      .. .. .. .. .. .. .. .. .. ..  e     B  u  s .. .. .. .. .. .. .. .. .. .. ..
    < 0c 00 12 b8 c0 00 01 01 00 d0 32 00 00

Two `12 e8` messages are sent; also there's a `18 e8` but I can't tell if there's any connection.
