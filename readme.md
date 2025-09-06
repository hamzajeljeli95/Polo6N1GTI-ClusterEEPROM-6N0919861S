<h1> VW POLO 6N1 GTI 6N0919861S Speedometer DUMP </h1>

The dump was performed using a CH341A PROGRAMMER TOOL.
I needed to correct the mileage for the cluster for my car since my old one died.

The Original dump has 211396 KM, The patched file has 478206 KM.

The patching process is explained by T@ch0S0ft Mileage Calc. as below :

----------------------------------------
Car type: VW Motometer - 24c02
The mileage is stored in the next lines:
0010: 00 15 00 15 00 15 00 15 00 15 00 15 00 15 00 15

WARNING: The mileage address depends on the dash version and
          can be stored in the lines from 10 to 60. But only in one line!

where the next bytes:
00 15 - is a mileage
----------------------------------------

In our case, the mileage was in 000050 and :
- 211396km = 9C33
- 478203km = BF74

Attached images and EEPROM DUMPS in this repo.

Cheers !