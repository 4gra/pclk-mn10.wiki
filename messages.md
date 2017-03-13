It's not yet clear to me if there's necessarily any connection between reads from and writes to the device.  It seems that many outbound commands return one of a set of 'status' messages rather than explicit acknowledgement.  Also I haven't actually yet tried to get the device to do anything but turn on and off, so this is all subject to change I guess...

Also it now seems 100% clear that not all the data uses whole bytes. I hope not everything will need to be replaced with binary readouts since we can see, e.g. obvious decimal time values occupying whole bytes.

## Common information

All messages in _and_ out seem to start with a length (OUT lengths 4-6, IN lengths 4?-28 seen in the wild).  Byte #2 is always 0x00 so far as I've found.

...apart from three 3-byte outliers with no length prefix, which I captured and one of which I am using:

    [0x00,0x60,0x00] <- this is the 'on' sequence
    [0x00,0x60,0x12] <- dunno
    [0x00,0x60,0x02] <- dunno

...perhaps some were captured erroneously, but 'on' _does not work_ with a [0x03] prefix, so...

## Inbound (device -> host) messages

I'm not even sure yet how to categorise the return messages but let's have a play.  Easiest determinant is message length which could of course yield false positives... however:

 - It looks as if the messages of length 4, 0x0d, 0x14 are returned in some sort of loose rotation and are to some variable extent queued for the next read.
 - It looks as if the messages of length 5 and 0x0e are returned during and after a change (in one case volume) has been made.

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

Perhaps there's some state, and they should be taken together.  Or not.

### Length 5

Status updates?  Triggered after a change in volume, appear amongst other reads:

    # vol min->min
    < 05 00 18 cf c0 00
    < 05 00 18 a4 c0 00

This pair seem to be sent even on a "nop" volume change. 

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

### Length 13 (0x0d)

These seem to be time/status messages, I've seen only two types:

#### Type 1: "0xca" AKA 'time'

often seen in 'rotation' with 20-byte messages and occasional 4-byte ones.

    0d 00 18 ca 63 01 ff ff ff ff 15 2a 26 06 <- time and (?)status
    0d 00 18 ca 63 01 ff ff ff ff 15 2a 26 06
    0d 00 18 ca 63 01 ff ff ff ff 15 2a 27 06
    0d 00 18 ca 63 01 ff ff ff ff 15 2a 27 06

and captured subsequently from libusb:

    0d 00 18 ca 63 01 ff ff ff ff 12 1c 12 00
    0d 00 18 ca 63 01 ff ff ff ff 12 1c 13 00
    0d 00 18 ca 63 01 ff ff ff ff 12 1c 14 00

Format:

    0: length (all messages)
    1: zero   (all messages)
    2: 0x18 ??
    3: 0xca ??
    4: 0x63 ??
    5: 0x01 ??
    6: 0xff ??
    7: 0xff ??
    8: 0xff ??
    9: 0xff ??
    A: hours
    B: minutes
    C: seconds
    D: 0 or 6 ??

#### Type 2: "0xc9" aka 'not time'

    0d 00 18 c9 e0 00 20 31 20 39 39 2e 35 30
    0d 00 18 c9 e0 00 00 00 20 20 20 20 20 20


### Length 0x0e / 14

These appear singly or in pairs following amidst blocks of changes - multiple volume changes in one second do not generate multiple events.  Changing volume level to/from any value, any number of times in one read, produces one of:

    < 0e 00 18 03 e0 00 01 08 00 ff f0 ff ff ff ff
    < 0e 00 18 03 e0 00 01 08 00 ff ff ff ff ff ff


### Length 0x12 / 18

Not seen these frequently. TBC.

    < 12 01 10 01 ff 00 00 40 4c 05 34 00 00 01 01 02

    < 12 00 18 c8 e0 54 41 50 45 00 00 00 00 00 00 35
    < 12 00 18 c8 e0 54 41 50 45 00 00 00 00 00 00 35
    < 12 00 18 c8 e0 54 41 50 45 00 00 00 00 00 00 35

    < 12 00 18 c8 6a 44 48 43 2d 4d 44 35 39 35 00 00
    < 12 00 18 c8 6a 44 48 43 2d 4d 44 35 39 35 00 00

    < 12 00 18 c8 e0 54 41 50 45 00 00 00 00 00 00 35
    < 12 00 18 c8 e0 54 41 50 45 00 00 00 00 00 00 35

### Length 0x14 / 20  

These are frequently returned seemingly 'in rotation' with 'time' responses.  They seem quite repetitive:

    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 06 32 31 01 34 32 ff
    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 06 32 31 00 34 32 ff
    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 06 32 31 01 34 32 ff
    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 06 32 31 00 34 32 ff
    [...]

also seen in libusb responses:

    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 31 38 00 32 38 ff
    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 31 38 02 32 38 ff
    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 31 38 00 32 38 ff
    14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 31 38 02 32 38 ff
    [...]

### Length 0x16 / 22

These are generated in response to incoming remote _or_ local button codes, seemingly regardless of whether they have an effect or not:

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
    # ll zz 18 c? c1 [code??   ] [ ?????            ] [volume] [ zeroes  ]

Note the decreasing volume encoded in the reply.

#### Weird Rotations

Repeatedly sending the 'on' command and performing four reads (other commands do similar):

    >> 00 60 00
     < 0d 00 18 ca 63 01 ff ff ff ff 16 1f 26 00
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 32 32 00 33 31 ff
     < 0d 00 18 ca 63 01 ff ff ff ff 16 1f 27 00
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 32 32 01 33 31 ff

    >> 00 60 00
     < 0d 00 18 ca 63 01 ff ff ff ff 16 1f 28 00
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 32 32 00 33 31 ff
     < 0d 00 18 ca 63 01 ff ff ff ff 16 1f 29 00
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 32 32 01 33 31 ff

    >> 00 60 00
     < 04 00 18 cb f0
     < 04 00 18 c8 f0
     < 0d 00 18 ca 63 01 ff ff ff ff 16 20 03 00
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 00 32 32 02 33 32 ff

    >> 00 60 00
     < 04 00 18 ca f0
     < 04 00 10 98 f0
     < 04 00 18 c9 f0
     < 04 00 12 b8 f0

A [longer 'rotation'](https://gist.github.com/eca6ee5bc86975449f7db170dcef69b1) can be seen here.

!?!?

#### Longer ...

Lots of longer responses which almost certainly include such data as CD- and MD-text, FM presets, etc.

TBC
