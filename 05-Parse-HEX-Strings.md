## Using iPython to parse single HEX Strings

There are many times when it is convenient to parse a single HEX string.

The HEX string might be copied from the Xcode Debug log or from the output of the [rPi DASH simulator](https://github.com/LoopKit/pod.git).

1. clone the OmniLoopMessageParser repository
2. cd to the top level directory for your clone
3. start ipython
4. import the functions you need for parsing
5. paste the HEX string as shown in the example
6. request the dictionary be printed for that message as shown in the example

Then repeat steps 5 and 6 as needed.

There are many variations for this procedure, this is the one I use.

After starting ipython, import these functions:
```
ipython
```
```
from parsers.messageLogs_functions import splitFullMsg
from util.misc import printDict
```

copy and paste this example to get started. Then modify the `hx=` line for the HEX string you want parsed and up arrow to print the result.

```
hx="177f7819140a1d18001f700000000fff0000"
```
and then 
```
[address, msgDict] = splitFullMsg(hx); printDict(msgDict)
```

The result on your screen should look like this:
```
  msgType =   0x1d
  msgMeaning =   PodStatus
  pod_progress =   8
  podOnTime =   3
  reservoir =   >50 u
  pulsesTotal =   62
  insulinDelivered =   3.1
  cmdSeqNum =   14
  extended_bolus_active =   False
  immediate_bolus_active =   False
  temp_basal_active =   False
  basal_active =   True
  pod_progress_meaning =   Running > 50U
  pulses_not_delivered =   0
  insulin_not_delivered =   0.0
  fault_bit =   0
  alerts_bit_mask =   0
  mlen =   12
  msg_body =   1d18001f700000000fff
  seqNum =   5
  rawHex =   177f7819140a1d18001f700000000fff0000
  CRC =   0x0000
```