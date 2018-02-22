The **SniperBox** is based on a _Arduino _NANO in combination with a _HM-10 BLE_ adapter.

The protocol is designed to be highly efficient and intended to provide the box a complete sequence of commands at once which could need some millisecods to some hours to execute.
during this time there is no need for the phone to have an open connection to the **SniperBox**.

The **SniperBox** rejects any additional commands during processing a command sequence.
Technically even interrupts and the BLE adapter are disabled to save power.
BLE and interrupts are re-enabled after command sequence is finished automatically. 

## Protocol between **PhotoSniper** and **SniperBox**

## Base command Syntax
Command | Parameter 1 | Parameter 2 
--- | --- | --- 
1 Byte | 1 Word | 1 Byte

word is encoded in Network byte-order which is big endian: 
```C
byte[] arr=new byte[]{(byte)((x>>8)&0xFF),(byte)(x&0xFF)}; 
```

## Command Sequence 

> [BeginTag] -> [CMD1] [CMD2] .. [CMDN] -> [ENDTAG]


## Defined commands, meaning and encoding

Usecase | description | ID | code | example symbolic | example code 
--- | --- | --- | --- | --- | ---
**trigger** | close shutter: no params | **B** | **0x01** | B,0,0 | 0x01 0x00 0x00 0x00
**release** | open shutter: no params | **C** | **0x02** | C,0,0 | 0x02 0x00 0x00 0x00
**delay** | exposure: ms, loop | **D** | **0x03** | D,100,2 | 0x03 0x00 0x64 0x02
**loop** | repeat: loops, 0 | **K** | **0x04** | K,10,0 | 0x04 0x00 0x0A 0x00
**IR camera ID** | select camera model: id, 0 | **H** | **0x05** | H,1,0 | 0x05 0x00 0x01 0x00
**stop** | interrupt: no params | **I** | **0x06** | I,0,0 | 0x06 0x00 0x00 0x00
**BLE** | on off toggle: 0..1,0 | **J** | **0x07** | J,1,0 | 0x07 0x00 0x01 0x00
**start** | start cmd | **<** | **0x00** | < | 0x00 0x01 0x02 0x03 
**stop** | stop cmd | **>** | **0x0F** | < | 0x0F 0x0F 0x0F 0x0F

## IR Camera IDs

Camera make | ID
--- | ---
Canon | 1
Nikon | 2
Minolta | 3
Olympus | 4
Pentax | 5
Sony | 6


At the moment only one camera can be supported at a single point in time but switching IR is potentially possible any time during a command sequence.


## Scripting

If you have more complex scenarios or want to prepare commands at home and only run them your photo location, just prepare a textfile containing the command sequence (symbolic mode ).
You can open and execute this file with Photosniper and reuse it over and over again!

commands must be line break or ; separated !

Example ( we take 10 picture of 100ms )

````
<        // start tag
B,0,0    // close shutter
D,100,1  // for 1 x 100ms
C,0,0    // open shutter again
D,1000,5 // wait for 5 x 1000 ms = 5 sec
K,10,0   // loop 10x
>        
````

