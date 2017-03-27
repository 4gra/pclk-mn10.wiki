Here's an excerpt of sending a volume change along with my notes.  In case it's not clear all digits are hexadecimal unless specified otherwise.

This is the "set volume" command:

    05: length
    00: always zero, always... who knows why
    60: address of the hifi device
    c0: 'amp' subsystem
    c8: 'volume' command
    38: volume value '7' (i.e. 7 << 3).

(Unfortunately for the volume parameter we don't use the whole byte: the first six bits represent volume

    000000 - MIN to
    110001 - MAX

and the last three bits are always zero so far as I can tell.)
[Side note, am I perhaps representing these numbers wrong?  Are lots of these values meant to be shifted?  I should probably check to see if some bytes ever differ from multiples of eight.  What would that mean, anyway?]



     < 05 00 18 c8 c7 38
    TX|.. .. .. .. ..  8
     < 16 00 18 c8 c1 00 05 00 02 56 4f 4c 55 4d 45 20 20 20 37 00 00 00 00
    TX|.. .. .. .. .. .. .. .. ..  V  O  L  U  M  E           7 .. .. .. ..
     < 0e 00 18 03 e0 00 01 05 00 ff f0 ff ff ff ff
    TX|.. .. .. .. .. .. .. .. .. .. .. .. .. .. ..
     < 0d 00 18 ca 63 01 ff ff ff ff 14 26 35 01
    TX|.. .. .. ..  c .. .. .. .. .. ..  &  5 ..
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 01 32 30 01 33 38 ff
    TX|.. .. .. .. .. ..                         ..  2  0 ..  3  8 ..
     < 0d 00 18 ca 63 01 ff ff ff ff 14 26 36 01
    TX|.. .. .. ..  c .. .. .. .. .. ..  &  6 ..
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 01 32 30 00 33 38 ff
    TX|.. .. .. .. .. ..                         ..  2  0 ..  3  8 ..
     < 0d 00 18 ca 63 01 ff ff ff ff 14 26 37 01
    TX|.. .. .. ..  c .. .. .. .. .. ..  &  7 ..
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 01 32 30 01 33 38 ff
    TX|.. .. .. .. .. ..                         ..  2  0 ..  3  8 ..
     < 0e 00 18 03 e0 00 01 05 00 ff ff ff ff ff ff
    TX|.. .. .. .. .. .. .. .. .. .. .. .. .. .. ..

