## Known issues

 * Occasionally, when reading measurements stored in memory the DMM will lockup in remote mode and requires a power cycle to fix. However, when following the reading procedure as per the datasheet (FETC?, R?, READ?) it seems to work reliably.

## SCPI commands

```
$$SY_FP
*CLS
*ESE
*ESE?
*ESR?
*IDN?
*OPC
*OPC?
*RST
*SRE
*SRE?
*STB?
*TST?
*WAI
CHIP
CHIP?
DMESg?
IDN-SGLT-PRI
IDN-SGLT-PRI?
INNEr:PRODuction:MODE
LICENSE
LICENSE?
LICENSE_ID?
LICENSE_KEY
LICENSE_PR?
LOAD:CALI:FILE?
MMEMory:UPLoad?
NET_BRIDGE_ADDR?
REBOOT
SCDP
SGLT-TEST-VAST-DATA.
SGLT-TEST-VAST-DATA?
SGLT-UPGRADE
SGLT-UPGRADE_CFG
SHELLCMD
SRLN
SRLN2MAC
SRLN?

CALCulate:CLEar[:IMMediate]
CALCulate:LIMit Subsystem
CALCulate:TRANsform:HISTogram Subsystem
CALCulate:SCALe Subsystem
CALCulate:AVERage Subsystem
CALCulate:SCALe:DB:REFerence
CALCulate:SCALe:DBM:REFerence
CALCulate:SCALe:FUNCtion
CALCulate:SCALe:REFerence:AUTO
CALCulate:SCALe[:STATe]

CALCulate:AVERage[:STATe]
CALCulate:AVERage:CLEar[:IMMediate]
CALCulate:AVERage:ALL?
CALCulate:AVERage:AVERage?
CALCulate:AVERage:COUNt?
CALCulate:AVERage:MAXimum?
CALCulate:AVERage:MINimum?
CALCulate:AVERage:PTPeak?
CALCulate:AVERage:SDEViation?

CONFigure?
CONFigure:CONTinuity
CONFigure:CURRent:{AC|DC}
CONFigure:DIODe
CONFigure:{FREQuency|PERiod}
CONFigure:{RESistance|FRESistance}
CONFigure:TEMPerature
CONFigure[:VOLTage]:{AC|DC}
CONFigure:CAPacitance

MEASure:CONTinuity?
MEASure:CURRent:{AC|DC}?
MEASure:DIODe?
MEASure:{FREQuency|PERiod}?
MEASure:{RESistance|FRESistance}?
MEASure:TEMPerature?
MEASure[:VOLTage]:{AC|DC}?
MEASure:CAPacitance?

[SENSe:]CURRent:{AC|DC}:NULL[:STATe]
[SENSe:]CURRent:{AC|DC}:NULL:VALue
[SENSe:]CURRent:{AC|DC}:NULL:VALue:AUTO
[SENSe:]CURRent:{AC|DC}:RANGe
[SENSe:]CURRent:{AC|DC}:RANGe:AUTO
[SENSe:]CURRent[:DC]:NPLC
[SENSe:]CURRent[:AC]: BANDwidth
[SENSe:]CURRent[:DC]: AZ[:STATe]
[SENSe]:CURRent[:DC]:FILTer[:STATe]

[SENSe:]{FREQuency|PERiod}:NULL[:STATe]
[SENSe:]{FREQuency|PERiod}:NULL:VALue
[SENSe:]{FREQuency|PERiod}:NULL:VALue:AUTO
[SENSe:]{FREQuency|PERiod}:VOLTage:RANGe
[SENSe:]{FREQuency|PERiod}:VOLTage:RANGe:AUTO
[SENSe:]{FREQuency|PERiod}:APERture

[SENSe:]{RESistance|FRESistance}:NPLC
[SENSe:]{RESistance|FRESistance}:NULL[:STATe]
[SENSe:]{RESistance|FRESistance}:NULL:VALue
[SENSe:]{RESistance|FRESistance}:NULL:VALue:AUTO
[SENSe:]{RESistance|FRESistance}:RANGe
[SENSe:]{RESistance|FRESistance}:RANGe:AUTO
[SENSe:]{RESistance|FRESistance}:AZ[:STATe]

[SENSe:]TEMPerature:NULL[:STATe]
[SENSe:]TEMPerature:NULL:VALue
[SENSe:]TEMPerature:NULL:VALue:AUTO
[SENSe:]TEMPerature:TRANsducer?
[SENSe:]TEMPerature:{UDEFine|MDEFine}:{THER|RTD}:TRANsducer:LIST?
[SENSe:]TEMPerature:{UDEFine|MDEFine}:{THER|RTD}:TRANsducer
[SENSe:]TEMPerature:{UDEFine|MDEFine}:{THER|RTD}:TRANsducer:POINt?

[SENSe:]VOLTage:{AC|DC}:NULL[:STATe]
[SENSe:]VOLTage:{AC|DC}:NULL:VALue
[SENSe:]VOLTage:{AC|DC}:NULL:VALue:AUTO
[SENSe:]VOLTage:{AC|DC}:RANGe
[SENSe:]VOLTage:{AC|DC}:RANGe:AUTO
[SENSe:]VOLTage[:DC]:NPLC
[SENSe:]VOLTage[:DC]:IMPedance
[SENSe:]VOLTage[:AC]: BANDwidth
[SENSe:]VOLTage[:DC]:AZ[:STATe]
[SENSe]:VOLTage[:DC]:FILTer[:STATe]

[SENSe:]CAPacitance:NULL[:STATe]
[SENSe:]CAPacitance:NULL:VALue
[SENSe:]CAPacitance:NULL:VALue:AUTO
[SENSe:]CAPacitance:RANGe
[SENSe:]CAPacitance:RANGe:AUTO

[SENSe:]CONTinuity:THReshold:VALue
[SENSe:]CONTinuity:VOLume:STATe

SYSTem:COMMunicate:LAN:IPADdress
SYSTem:COMMunicate:LAN:SMASk
SYSTem:COMMunicate:GPIB:ADDRess
SYSTem:COMMunicate:LAN:TYPE
SYSTem:COMMunicate:LAN:GATeway

TRIGger:COUNt
TRIGger:DELay
TRIGger:DELay:AUTO
TRIGger:SLOPe
TRIGger:SOURce

ROUTe:STATe
ROUTe:SCAN
ROUTe:STARt
ROUTe:FUNCtion
ROUTe:DELay
ROUTe:COUNt:AUTO
ROUTe:COUNt
ROUTe:LIMIt:{HIGH|LOW}
ROUTe:DATA?
ROUTe:CHANnel
ROUTe:CHANnel?
ROUTe:RELAtive
ROUTe:IMPedance
ROUTe:TEMPerature:RTD
ROUTe:TEMPerature:THER
ROUTe:TEMPerature:UNIT
ROUTe:{FREQuency|PERiod}
ROUTe:{DCV|DCI}:AZ
```