I've not spotted the minidisc eject command yet. However there's a command which looks like the CD eject command but which in fact seems to query the status of the minidisc in some way:


    # no MD
    >> 06 00 60 b0 54 00 01
     < 05 00 12 b8 0e 54
 
note that lots of 'error' type messages seem to be length 5, similar format to the above.  I don't know what that means particularly, but note the "54" (what I'd consider the command id) being sent back.

I then decided to insert the MD and send the same command continuously to see what happened:

    # insert MD
    >> 06 00 60 b0 54 00 01
     < 05 00 12 b8 0e 54

note the error response, I polled too soon in this case, but then:

     < 19 00 12 b8 e8 00 01 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
     < 16 00 12 b8 c1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
     < 0c 00 12 b8 c0 00 01 00 00 20 30 00 00
     < 0c 00 12 b8 c0 00 01 01 00 20 30 00 00
     < 11 00 12 b8 71 00 01 01 01 0e 00 27 36 00 00 00 00 00
     < 11 00 12 b8 70 00 01 00 00 10 00 00 00 13 00 08 02 00
     < 14 00 12 b8 e0 31 00 31 34 00 00 00 33 39 00 00 35 34 00 a3 00
     < 0d 00 18 ca 63 01 ff ff ff ff 12 19 1e 05
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 05 31 38 00 32 35 ff
     < 0d 00 18 ca 63 01 ff ff ff ff 12 19 1f 05
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 05 31 38 01 32 35 ff
     < 0d 00 18 ca 63 01 ff ff ff ff 12 19 20 05
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 05 31 38 00 32 35 ff
     < 0d 00 18 ca 63 01 ff ff ff ff 12 19 21 05
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 05 31 38 01 32 35 ff

note the event messages announcing the arrival of the MD, before the regular timestamp type messages.  Then...

    >> 06 00 60 b0 54 00 01
     < 09 00 12 b8 54 00 01 00 23 04
     < 0d 00 18 ca 63 01 ff ff ff ff 12 19 22 05
     < 14 00 18 ca e2 01 20 20 20 20 20 20 20 20 05 31 38 00 32 35 ff

Success!  The "b0 54" message returns something useful.  Subsequent calls to this command return identical status regardless of mode:

    >> 06 00 60 b0 54 00 01
     < 09 00 12 b8 54 00 01 00 23 04

Note that actually it doesn't seem to care about that final bit:

    >> 06 00 60 b0 54 00 00
     < 09 00 12 b8 54 00 01 00 23 04

However changing any other bit in the final two bytes results in the error status:

    >> 06 00 60 b0 54 00 08
     < 05 00 12 b8 0e 54
