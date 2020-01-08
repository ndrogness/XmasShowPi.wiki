Welcome to the XmasShowPi wiki!

# A few material notes regarding the project:

## FM transmitter

you can build your own in software using a GPIO pin, build in hardware (hard to handle drift and interference), or just purchase one with a dsp which is by far the easiest and most stable.  Here is one I tested and fought with for years:

[Adafruit FM Transmitter](https://www.amazon.com/Adafruit-Stereo-Transmitter-RBDS-Breakout/dp/B00SK8ME4Y)

The raspberry pi can't handle the i2c communication with this device, so I ended up using a microcontroller to handle the communication with the fm transmitter.  However, in hindsight, I should have just bought an fm transmitter with a dsp to do this.  I ordered this one to do just that but it arrived too late to change out which is why you will see the microcontroller on the protohat.  Nonetheless, I tested it and it works great but doesn't have software control:

[Mini-Digital-FM-Transmitter-Module](https://www.amazon.com/Mini-Digital-FM-Transmitter-Module/dp/B01N7DIRE9)

## Relays

I used 2 x 8 channel relays controlled by 16 PI gpio pins.  This gave me control of 16 outputs. These are 5V relays but can be controlled by the PIs 3.3V gpio pins without logic level shifting, however, you will need a good 5V power supply to power the relays for them all to be on at the same time (see me for details).  I originally used mechanical relays since they are cheap and very durable:

[SainSmart-101-70-102-8-Channel-Relay-Module](https://www.amazon.com/SainSmart-101-70-102-8-Channel-Relay-Module/dp/B0057OC5WK)

They do work great but make a lot of clicking noise and cause a fair amount of emf noise.  I opted to go with solid state relays this year to try them out.  They work great but aren't rated for the same long lifetime duration before they fail and are more expensive:

[SainSmart-Solid-State-Module-Trigger](https://www.amazon.com/SainSmart-Solid-State-Module-Trigger/dp/B00ZZWIR58)

## Pi hat permaproto board

You will see in the pictures that I used prototype hat board.  The reasons for this are:

* solderless breadboard are problematic at times, jumpers suck and contacts dont make good connections when you're throwing current around.  Soldering is always better, in general.

* I reuse my PIs in various projects, but leave the wiring in the project enclosure connected to the prototype hat.

Here is the prototyping hat I used:
[Electronics-Salon-Prototype-Breakout-Raspberry-Breadboard](https://www.amazon.com/Electronics-Salon-Prototype-Breakout-Raspberry-Breadboard/dp/B07BF8Z3HS)



## Power cord

The main power cord to the enclosure was hard to find given the specs I wanted, 12 awg at least 10 ft, with outdoor rating.  Here is the one i ended up going with:

[Superior-Electric-EC123-15-5-15P-Electrical](https://www.amazon.com/Superior-Electric-EC123-15-5-15P-Electrical/dp/B00T6M9YDM)


## The rest

The rest of the parts were just electrical stuff like the enclosure, a gfi, a switch, lever locks, etc... all of which I purchased at Menards.

