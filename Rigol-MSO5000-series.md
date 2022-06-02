## Known issues

### Slow boot as firmware phones home

 * __Issue:__ According to [this trusted report](https://www.eevblog.com/forum/testgear/hacking-the-rigol-mso5000-series-oscilloscopes/msg2634915/#msg2634915), network access delays booting when the firmware starts. The firmware "phones home".
 * __Impact:__ Security and privacy issue. Time wasting issue.
 * __Resolutions:__
   * Keep the device offline (safest).
   * Configure your network to firewall / null route the device.

## SCPI commands

```
ACQuire      :ACQuire:AVERages                                   hori               27     -1    0     
ACQuire      :ACQuire:AVERages?                                  hori               27     -1    1     
ACQuire      :ACQuire:MDEPth                                     hori               1288   -1    2      pts 
ACQuire      :ACQuire:MDEPth?                                    hori               28     -1    3      pts 
ACQuire      :ACQuire:SRATe?                                     hori               1286   -1    4      Sas 
ACQuire      :ACQuire:LA:SRATe?                                  hori               1309   -1    4      Sas 
ACQuire      :ACQuire:LA:MDEPth?                                 hori               1310   -1    3      Sas 
ACQuire      :ACQuire:TYPE                                       hori               1312   -1    5      Sas 
ACQuire      :ACQuire:TYPE?                                      hori               1312   -1    6      Sas 
ACQuire      :ACQuire:AALias                                     hori               1290   -1    7      Sas 
ACQuire      :ACQuire:AALias?                                    hori               1290   -1    8      Sas 
ACQuire      :ACQuire:INTerleave                                 hori               1289   -1    7      Sas 
ACQuire      :ACQuire:INTerleave?                                hori               1289   -1    8      Sas 
BUS1         :BUS1:MODE                                          decode1            8449   -1    0     
BUS1         :BUS1:MODE?                                         decode1            8449   -1    1     
BUS1         :BUS1:DISPlay                                       decode1            8450   -1    2     
BUS1         :BUS1:DISPlay?                                      decode1            8450   -1    3     
BUS1         :BUS1:FORMat                                        decode1            8471   -1    4     
BUS1         :BUS1:FORMat?                                       decode1            8471   -1    5     
BUS1         :BUS1:EVENt                                         decode1            8475   -1    2     
BUS1         :BUS1:EVENt?                                        decode1            8475   -1    3     
BUS1         :BUS1:EVENt:FORMat                                  decode1            8478   -1    6     
BUS1         :BUS1:EVENt:FORMat?                                 decode1            8478   -1    7     
BUS1         :BUS1:EVENt:VIEW                                    decode1            8480   -1    8     
BUS1         :BUS1:EVENt:VIEW?                                   decode1            8480   -1    9     
BUS1         :BUS1:LABel                                         decode1            8473   -1    2     
BUS1         :BUS1:LABel?                                        decode1            8473   -1    3     
BUS1         :BUS1:EEXPort                                       decode1            16     -1    10    
BUS1         :BUS1:DATA?                                         decode1            14     -1    11    
BUS1         :BUS1:POSition                                      decode1            17     -1    12    
BUS1         :BUS1:POSition?                                     decode1            8472   -1    13    
BUS1         :BUS1:THReshold                                     decode1            5      -1    15    
BUS1         :BUS1:THReshold?                                    decode1            5      -1    17    
BUS1         :BUS1:PARallel:CLK                                  decode1            8453   -1    18    
BUS1         :BUS1:PARallel:CLK?                                 decode1            8453   -1    19    
BUS1         :BUS1:PARallel:SLOPe                                decode1            8454   -1    20    
BUS1         :BUS1:PARallel:SLOPe?                               decode1            8454   -1    21    
BUS1         :BUS1:PARallel:BUS                                  decode1            8458   -1    22    
BUS1         :BUS1:PARallel:BUS?                                 decode1            8458   -1    23    
BUS1         :BUS1:PARallel:WIDTh                                decode1            8459   -1    12    
BUS1         :BUS1:PARallel:WIDTh?                               decode1            8459   -1    13    
BUS1         :BUS1:PARallel:BITX                                 decode1            8460   -1    12    
BUS1         :BUS1:PARallel:BITX?                                decode1            8460   -1    13    
BUS1         :BUS1:PARallel:SOURce                               decode1            8461   -1    24    
BUS1         :BUS1:PARallel:SOURce?                              decode1            8461   -1    25    
BUS1         :BUS1:PARallel:POLarity                             decode1            8467   -1    26    
BUS1         :BUS1:PARallel:POLarity?                            decode1            8467   -1    27    
BUS1         :BUS1:PARallel:NREJect                              decode1            8462   -1    2     
BUS1         :BUS1:PARallel:NREJect?                             decode1            8462   -1    3     
BUS1         :BUS1:PARallel:NRTime                               decode1            8465   -1    28    
BUS1         :BUS1:PARallel:NRTime?                              decode1            8465   -1    29    
BUS1         :BUS1:RS232:TX                                      decode1            8486   -1    18    
BUS1         :BUS1:RS232:TX?                                     decode1            8486   -1    19    
BUS1         :BUS1:RS232:RX                                      decode1            8487   -1    18    
BUS1         :BUS1:RS232:RX?                                     decode1            8487   -1    19    
BUS1         :BUS1:RS232:POLarity                                decode1            8490   -1    30    
BUS1         :BUS1:RS232:POLarity?                               decode1            8490   -1    31    
BUS1         :BUS1:RS232:ENDian                                  decode1            8495   -1    32    
BUS1         :BUS1:RS232:ENDian?                                 decode1            8495   -1    33    
BUS1         :BUS1:RS232:BAUD                                    decode1            8481   -1    12     bps 
BUS1         :BUS1:RS232:BAUD?                                   decode1            8481   -1    13     bps 
BUS1         :BUS1:RS232:BUSer                                   decode1            8481   -1    12     bps 
BUS1         :BUS1:RS232:BUSer?                                  decode1            8481   -1    13     bps 
BUS1         :BUS1:RS232:DBITs                                   decode1            8491   -1    34     bps 
BUS1         :BUS1:RS232:DBITs?                                  decode1            8491   -1    35     bps 
BUS1         :BUS1:RS232:SBITs                                   decode1            8492   -1    36     bps 
BUS1         :BUS1:RS232:SBITs?                                  decode1            8492   -1    37     bps 
BUS1         :BUS1:RS232:PARity                                  decode1            8493   -1    38     bps 
BUS1         :BUS1:RS232:PARity?                                 decode1            8493   -1    39     bps 
BUS1         :BUS1:RS232:PACKet                                  decode1            8494   -1    2      bps 
BUS1         :BUS1:RS232:PACKet?                                 decode1            8494   -1    3      bps 
BUS1         :BUS1:RS232:PEND                                    decode1            8496   -1    40     bps 
BUS1         :BUS1:RS232:PEND?                                   decode1            8496   -1    41     bps 
BUS1         :BUS1:IIC:SCLK:SOURce                               decode1            8498   -1    24     bps 
BUS1         :BUS1:IIC:SCLK:SOURce?                              decode1            8498   -1    25     bps 
BUS1         :BUS1:IIC:SDA:SOURce                                decode1            8499   -1    24     bps 
BUS1         :BUS1:IIC:SDA:SOURce?                               decode1            8499   -1    25     bps 
BUS1         :BUS1:IIC:ADDRess                                   decode1            8503   -1    42     bps 
BUS1         :BUS1:IIC:ADDRess?                                  decode1            8503   -1    43     bps 
BUS1         :BUS1:SPI:SCLK:SOURce                               decode1            8509   -1    24     bps 
BUS1         :BUS1:SPI:SCLK:SOURce?                              decode1            8509   -1    25     bps 
BUS1         :BUS1:SPI:SCLK:SLOPe                                decode1            8516   -1    30     bps 
BUS1         :BUS1:SPI:SCLK:SLOPe?                               decode1            8516   -1    31     bps 
BUS1         :BUS1:SPI:MISO:SOURce                               decode1            8510   -1    18     bps 
BUS1         :BUS1:SPI:MISO:SOURce?                              decode1            8510   -1    19     bps 
BUS1         :BUS1:SPI:MISO:POLarity                             decode1            8517   -1    44     bps 
BUS1         :BUS1:SPI:MISO:POLarity?                            decode1            8517   -1    45     bps 
BUS1         :BUS1:SPI:MOSI:SOURce                               decode1            8511   -1    18     bps 
BUS1         :BUS1:SPI:MOSI:SOURce?                              decode1            8511   -1    19     bps 
BUS1         :BUS1:SPI:MOSI:POLarity                             decode1            8517   -1    44     bps 
BUS1         :BUS1:SPI:MOSI:POLarity?                            decode1            8517   -1    45     bps 
BUS1         :BUS1:SPI:DBITs                                     decode1            8520   -1    12     bps 
BUS1         :BUS1:SPI:DBITs?                                    decode1            8520   -1    13     bps 
BUS1         :BUS1:SPI:ENDian                                    decode1            8521   -1    46     bps 
BUS1         :BUS1:SPI:ENDian?                                   decode1            8521   -1    47     bps 
BUS1         :BUS1:SPI:MODE                                      decode1            8507   -1    48     bps 
BUS1         :BUS1:SPI:MODE?                                     decode1            8507   -1    49     bps 
BUS1         :BUS1:SPI:TIMeout:TIME                              decode1            8519   -1    28     s 
BUS1         :BUS1:SPI:TIMeout:TIME?                             decode1            8519   -1    29     s 
BUS1         :BUS1:SPI:SS:SOURce                                 decode1            8508   -1    24     s 
BUS1         :BUS1:SPI:SS:SOURce?                                decode1            8508   -1    25     s 
BUS1         :BUS1:SPI:SS:POLarity                               decode1            8518   -1    44     s 
BUS1         :BUS1:SPI:SS:POLarity?                              decode1            8518   -1    45     s 
BUS1         :BUS1:CAN:SOURce                                    decode1            8532   -1    24     s 
BUS1         :BUS1:CAN:SOURce?                                   decode1            8532   -1    25     s 
BUS1         :BUS1:CAN:STYPe                                     decode1            8530   -1    50     s 
BUS1         :BUS1:CAN:STYPe?                                    decode1            8530   -1    51     s 
BUS1         :BUS1:CAN:BAUD                                      decode1            8534   -1    12     bs 
BUS1         :BUS1:CAN:BAUD?                                     decode1            8534   -1    13     bs 
BUS1         :BUS1:CAN:BUSer                                     decode1            8534   -1    12     bs 
BUS1         :BUS1:CAN:BUSer?                                    decode1            8534   -1    13     bs 
BUS1         :BUS1:CAN:SPOint                                    decode1            8538   -1    12     bs 
BUS1         :BUS1:CAN:SPOint?                                   decode1            8538   -1    13     bs 
BUS1         :BUS1:FLEXray:BAUD                                  decode1            8542   -1    12     bs 
BUS1         :BUS1:FLEXray:BAUD?                                 decode1            8542   -1    13     bs 
BUS1         :BUS1:FLEXray:SOURce                                decode1            8540   -1    24     bs 
BUS1         :BUS1:FLEXray:SOURce?                               decode1            8540   -1    25     bs 
BUS1         :BUS1:FLEXray:SPOint                                decode1            8544   -1    12     bs 
BUS1         :BUS1:FLEXray:SPOint?                               decode1            8544   -1    13     bs 
BUS1         :BUS1:FLEXray:STYPe                                 decode1            8545   -1    52     bs 
BUS1         :BUS1:FLEXray:STYPe?                                decode1            8545   -1    53     bs 
BUS1         :BUS1:LIN:BAUD                                      decode1            8525   -1    12     bs 
BUS1         :BUS1:LIN:BAUD?                                     decode1            8525   -1    13     bs 
BUS1         :BUS1:LIN:BUSer                                     decode1            8525   -1    12     bs 
BUS1         :BUS1:LIN:BUSer?                                    decode1            8525   -1    13     bs 
BUS1         :BUS1:LIN:IDFormat                                  decode1            8527   -1    54     bs 
BUS1         :BUS1:LIN:IDFormat?                                 decode1            8527   -1    55     bs 
BUS1         :BUS1:LIN:POLarity                                  decode1            8529   -1    2      bs 
BUS1         :BUS1:LIN:POLarity?                                 decode1            8529   -1    3      bs 
BUS1         :BUS1:LIN:SOURce                                    decode1            8522   -1    24     bs 
BUS1         :BUS1:LIN:SOURce?                                   decode1            8522   -1    25     bs 
BUS1         :BUS1:LIN:STANdard                                  decode1            8528   -1    56     bs 
BUS1         :BUS1:LIN:STANdard?                                 decode1            8528   -1    57     bs 
BUS1         :BUS1:IIS:SOURce:CLOCk                              decode1            8549   -1    24     bs 
BUS1         :BUS1:IIS:SOURce:CLOCk?                             decode1            8549   -1    25     bs 
BUS1         :BUS1:IIS:SOURce:DATA                               decode1            8551   -1    24     bs 
BUS1         :BUS1:IIS:SOURce:DATA?                              decode1            8551   -1    25     bs 
BUS1         :BUS1:IIS:SOURce:WSELect                            decode1            8550   -1    24     bs 
BUS1         :BUS1:IIS:SOURce:WSELect?                           decode1            8550   -1    25     bs 
BUS1         :BUS1:IIS:ALIGnment                                 decode1            8558   -1    58     bs 
BUS1         :BUS1:IIS:ALIGnment?                                decode1            8558   -1    59     bs 
BUS1         :BUS1:IIS:CLOCk:SLOPe                               decode1            8555   -1    60     bs 
BUS1         :BUS1:IIS:CLOCk:SLOPe?                              decode1            8555   -1    61     bs 
BUS1         :BUS1:IIS:RWIDth                                    decode1            8556   -1    12     bs 
BUS1         :BUS1:IIS:RWIDth?                                   decode1            8556   -1    13     bs 
BUS1         :BUS1:M1553:SOURce                                  decode1            8563   -1    62     bs 
BUS1         :BUS1:M1553:SOURce?                                 decode1            8563   -1    63     bs 
BUS2         :BUS2:MODE                                          decode2            8449   -1    0     
BUS2         :BUS2:MODE?                                         decode2            8449   -1    1     
BUS2         :BUS2:DISPlay                                       decode2            8450   -1    2     
BUS2         :BUS2:DISPlay?                                      decode2            8450   -1    3     
BUS2         :BUS2:FORMat                                        decode2            8471   -1    4     
BUS2         :BUS2:FORMat?                                       decode2            8471   -1    5     
BUS2         :BUS2:EVENt                                         decode2            8475   -1    2     
BUS2         :BUS2:EVENt?                                        decode2            8475   -1    3     
BUS2         :BUS2:EVENt:FORMat                                  decode2            8478   -1    6     
BUS2         :BUS2:EVENt:FORMat?                                 decode2            8478   -1    7     
BUS2         :BUS2:EVENt:VIEW                                    decode2            8480   -1    8     
BUS2         :BUS2:EVENt:VIEW?                                   decode2            8480   -1    9     
BUS2         :BUS2:LABel                                         decode2            8473   -1    2     
BUS2         :BUS2:LABel?                                        decode2            8473   -1    3     
BUS2         :BUS2:EEXPort                                       decode2            16     -1    10    
BUS2         :BUS2:DATA?                                         decode2            14     -1    11    
BUS2         :BUS2:POSition                                      decode2            17     -1    12    
BUS2         :BUS2:POSition?                                     decode2            8472   -1    13    
BUS2         :BUS2:THReshold                                     decode2            5      -1    15    
BUS2         :BUS2:THReshold?                                    decode2            5      -1    17    
BUS2         :BUS2:PARallel:CLK                                  decode2            8453   -1    18    
BUS2         :BUS2:PARallel:CLK?                                 decode2            8453   -1    19    
BUS2         :BUS2:PARallel:SLOPe                                decode2            8454   -1    20    
BUS2         :BUS2:PARallel:SLOPe?                               decode2            8454   -1    21    
BUS2         :BUS2:PARallel:BUS                                  decode2            8458   -1    22    
BUS2         :BUS2:PARallel:BUS?                                 decode2            8458   -1    23    
BUS2         :BUS2:PARallel:WIDTh                                decode2            8459   -1    12    
BUS2         :BUS2:PARallel:WIDTh?                               decode2            8459   -1    13    
BUS2         :BUS2:PARallel:BITX                                 decode2            8460   -1    12    
BUS2         :BUS2:PARallel:BITX?                                decode2            8460   -1    13    
BUS2         :BUS2:PARallel:SOURce                               decode2            8461   -1    24    
BUS2         :BUS2:PARallel:SOURce?                              decode2            8461   -1    25    
BUS2         :BUS2:PARallel:POLarity                             decode2            8467   -1    26    
BUS2         :BUS2:PARallel:POLarity?                            decode2            8467   -1    27    
BUS2         :BUS2:PARallel:NREJect                              decode2            8462   -1    2     
BUS2         :BUS2:PARallel:NREJect?                             decode2            8462   -1    3     
BUS2         :BUS2:PARallel:NRTime                               decode2            8465   -1    28    
BUS2         :BUS2:PARallel:NRTime?                              decode2            8465   -1    29    
BUS2         :BUS2:RS232:TX                                      decode2            8486   -1    18    
BUS2         :BUS2:RS232:TX?                                     decode2            8486   -1    19    
BUS2         :BUS2:RS232:RX                                      decode2            8487   -1    18    
BUS2         :BUS2:RS232:RX?                                     decode2            8487   -1    19    
BUS2         :BUS2:RS232:POLarity                                decode2            8490   -1    30    
BUS2         :BUS2:RS232:POLarity?                               decode2            8490   -1    31    
BUS2         :BUS2:RS232:ENDian                                  decode2            8495   -1    32    
BUS2         :BUS2:RS232:ENDian?                                 decode2            8495   -1    33    
BUS2         :BUS2:RS232:BAUD                                    decode2            8481   -1    12     bps 
BUS2         :BUS2:RS232:BAUD?                                   decode2            8481   -1    13     bps 
BUS2         :BUS2:RS232:BUSer                                   decode2            8481   -1    12     bps 
BUS2         :BUS2:RS232:BUSer?                                  decode2            8481   -1    13     bps 
BUS2         :BUS2:RS232:DBITs                                   decode2            8491   -1    34     bps 
BUS2         :BUS2:RS232:DBITs?                                  decode2            8491   -1    35     bps 
BUS2         :BUS2:RS232:SBITs                                   decode2            8492   -1    36     bps 
BUS2         :BUS2:RS232:SBITs?                                  decode2            8492   -1    37     bps 
BUS2         :BUS2:RS232:PARity                                  decode2            8493   -1    38     bps 
BUS2         :BUS2:RS232:PARity?                                 decode2            8493   -1    39     bps 
BUS2         :BUS2:RS232:PACKet                                  decode2            8494   -1    2      bps 
BUS2         :BUS2:RS232:PACKet?                                 decode2            8494   -1    3      bps 
BUS2         :BUS2:RS232:PEND                                    decode2            8496   -1    40     bps 
BUS2         :BUS2:RS232:PEND?                                   decode2            8496   -1    41     bps 
BUS2         :BUS2:IIC:SCLK:SOURce                               decode2            8498   -1    24     bps 
BUS2         :BUS2:IIC:SCLK:SOURce?                              decode2            8498   -1    25     bps 
BUS2         :BUS2:IIC:SDA:SOURce                                decode2            8499   -1    24     bps 
BUS2         :BUS2:IIC:SDA:SOURce?                               decode2            8499   -1    25     bps 
BUS2         :BUS2:IIC:ADDRess                                   decode2            8503   -1    42     bps 
BUS2         :BUS2:IIC:ADDRess?                                  decode2            8503   -1    43     bps 
BUS2         :BUS2:SPI:SCLK:SOURce                               decode2            8509   -1    24     bps 
BUS2         :BUS2:SPI:SCLK:SOURce?                              decode2            8509   -1    25     bps 
BUS2         :BUS2:SPI:SCLK:SLOPe                                decode2            8516   -1    30     bps 
BUS2         :BUS2:SPI:SCLK:SLOPe?                               decode2            8516   -1    31     bps 
BUS2         :BUS2:SPI:MISO:SOURce                               decode2            8510   -1    18     bps 
BUS2         :BUS2:SPI:MISO:SOURce?                              decode2            8510   -1    19     bps 
BUS2         :BUS2:SPI:MISO:POLarity                             decode2            8517   -1    44     bps 
BUS2         :BUS2:SPI:MISO:POLarity?                            decode2            8517   -1    45     bps 
BUS2         :BUS2:SPI:MOSI:SOURce                               decode2            8511   -1    18     bps 
BUS2         :BUS2:SPI:MOSI:SOURce?                              decode2            8511   -1    19     bps 
BUS2         :BUS2:SPI:MOSI:POLarity                             decode2            8517   -1    44     bps 
BUS2         :BUS2:SPI:MOSI:POLarity?                            decode2            8517   -1    45     bps 
BUS2         :BUS2:SPI:DBITs                                     decode2            8520   -1    12     bps 
BUS2         :BUS2:SPI:DBITs?                                    decode2            8520   -1    13     bps 
BUS2         :BUS2:SPI:ENDian                                    decode2            8521   -1    46     bps 
BUS2         :BUS2:SPI:ENDian?                                   decode2            8521   -1    47     bps 
BUS2         :BUS2:SPI:MODE                                      decode2            8507   -1    48     bps 
BUS2         :BUS2:SPI:MODE?                                     decode2            8507   -1    49     bps 
BUS2         :BUS2:SPI:TIMeout:TIME                              decode2            8519   -1    28     s 
BUS2         :BUS2:SPI:TIMeout:TIME?                             decode2            8519   -1    29     s 
BUS2         :BUS2:SPI:SS:SOURce                                 decode2            8508   -1    24     s 
BUS2         :BUS2:SPI:SS:SOURce?                                decode2            8508   -1    25     s 
BUS2         :BUS2:SPI:SS:POLarity                               decode2            8518   -1    44     s 
BUS2         :BUS2:SPI:SS:POLarity?                              decode2            8518   -1    45     s 
BUS2         :BUS2:CAN:SOURce                                    decode2            8532   -1    24     s 
BUS2         :BUS2:CAN:SOURce?                                   decode2            8532   -1    25     s 
BUS2         :BUS2:CAN:STYPe                                     decode2            8530   -1    50     s 
BUS2         :BUS2:CAN:STYPe?                                    decode2            8530   -1    51     s 
BUS2         :BUS2:CAN:BAUD                                      decode2            8534   -1    12     bs 
BUS2         :BUS2:CAN:BAUD?                                     decode2            8534   -1    13     bs 
BUS2         :BUS2:CAN:BUSer                                     decode2            8534   -1    12     bs 
BUS2         :BUS2:CAN:BUSer?                                    decode2            8534   -1    13     bs 
BUS2         :BUS2:CAN:SPOint                                    decode2            8538   -1    12     bs 
BUS2         :BUS2:CAN:SPOint?                                   decode2            8538   -1    13     bs 
BUS2         :BUS2:FLEXray:BAUD                                  decode2            8542   -1    12     bs 
BUS2         :BUS2:FLEXray:BAUD?                                 decode2            8542   -1    13     bs 
BUS2         :BUS2:FLEXray:SOURce                                decode2            8540   -1    24     bs 
BUS2         :BUS2:FLEXray:SOURce?                               decode2            8540   -1    25     bs 
BUS2         :BUS2:FLEXray:SPOint                                decode2            8544   -1    12     bs 
BUS2         :BUS2:FLEXray:SPOint?                               decode2            8544   -1    13     bs 
BUS2         :BUS2:FLEXray:STYPe                                 decode2            8545   -1    52     bs 
BUS2         :BUS2:FLEXray:STYPe?                                decode2            8545   -1    53     bs 
BUS2         :BUS2:LIN:BAUD                                      decode2            8525   -1    12     bs 
BUS2         :BUS2:LIN:BAUD?                                     decode2            8525   -1    13     bs 
BUS2         :BUS2:LIN:BUSer                                     decode2            8525   -1    12     bs 
BUS2         :BUS2:LIN:BUSer?                                    decode2            8525   -1    13     bs 
BUS2         :BUS2:LIN:IDFormat                                  decode2            8527   -1    54     bs 
BUS2         :BUS2:LIN:IDFormat?                                 decode2            8527   -1    55     bs 
BUS2         :BUS2:LIN:POLarity                                  decode2            8529   -1    2      bs 
BUS2         :BUS2:LIN:POLarity?                                 decode2            8529   -1    3      bs 
BUS2         :BUS2:LIN:SOURce                                    decode2            8522   -1    24     bs 
BUS2         :BUS2:LIN:SOURce?                                   decode2            8522   -1    25     bs 
BUS2         :BUS2:LIN:STANdard                                  decode2            8528   -1    56     bs 
BUS2         :BUS2:LIN:STANdard?                                 decode2            8528   -1    57     bs 
BUS2         :BUS2:IIS:SOURce:CLOCk                              decode2            8549   -1    24     bs 
BUS2         :BUS2:IIS:SOURce:CLOCk?                             decode2            8549   -1    25     bs 
BUS2         :BUS2:IIS:SOURce:DATA                               decode2            8551   -1    24     bs 
BUS2         :BUS2:IIS:SOURce:DATA?                              decode2            8551   -1    25     bs 
BUS2         :BUS2:IIS:SOURce:WSELect                            decode2            8550   -1    24     bs 
BUS2         :BUS2:IIS:SOURce:WSELect?                           decode2            8550   -1    25     bs 
BUS2         :BUS2:IIS:ALIGnment                                 decode2            8558   -1    58     bs 
BUS2         :BUS2:IIS:ALIGnment?                                decode2            8558   -1    59     bs 
BUS2         :BUS2:IIS:CLOCk:SLOPe                               decode2            8555   -1    60     bs 
BUS2         :BUS2:IIS:CLOCk:SLOPe?                              decode2            8555   -1    61     bs 
BUS2         :BUS2:IIS:RWIDth                                    decode2            8556   -1    12     bs 
BUS2         :BUS2:IIS:RWIDth?                                   decode2            8556   -1    13     bs 
BUS2         :BUS2:M1553:SOURce                                  decode2            8563   -1    62     bs 
BUS2         :BUS2:M1553:SOURce?                                 decode2            8563   -1    63     bs 
BUS3         :BUS3:MODE                                          decode3            8449   -1    0     
BUS3         :BUS3:MODE?                                         decode3            8449   -1    1     
BUS3         :BUS3:DISPlay                                       decode3            8450   -1    2     
BUS3         :BUS3:DISPlay?                                      decode3            8450   -1    3     
BUS3         :BUS3:FORMat                                        decode3            8471   -1    4     
BUS3         :BUS3:FORMat?                                       decode3            8471   -1    5     
BUS3         :BUS3:EVENt                                         decode3            8475   -1    2     
BUS3         :BUS3:EVENt?                                        decode3            8475   -1    3     
BUS3         :BUS3:EVENt:FORMat                                  decode3            8478   -1    6     
BUS3         :BUS3:EVENt:FORMat?                                 decode3            8478   -1    7     
BUS3         :BUS3:EVENt:VIEW                                    decode3            8480   -1    8     
BUS3         :BUS3:EVENt:VIEW?                                   decode3            8480   -1    9     
BUS3         :BUS3:LABel                                         decode3            8473   -1    2     
BUS3         :BUS3:LABel?                                        decode3            8473   -1    3     
BUS3         :BUS3:EEXPort                                       decode3            16     -1    10    
BUS3         :BUS3:DATA?                                         decode3            14     -1    11    
BUS3         :BUS3:POSition                                      decode3            17     -1    12    
BUS3         :BUS3:POSition?                                     decode3            8472   -1    13    
BUS3         :BUS3:THReshold                                     decode3            5      -1    15    
BUS3         :BUS3:THReshold?                                    decode3            5      -1    17    
BUS3         :BUS3:PARallel:CLK                                  decode3            8453   -1    18    
BUS3         :BUS3:PARallel:CLK?                                 decode3            8453   -1    19    
BUS3         :BUS3:PARallel:SLOPe                                decode3            8454   -1    20    
BUS3         :BUS3:PARallel:SLOPe?                               decode3            8454   -1    21    
BUS3         :BUS3:PARallel:BUS                                  decode3            8458   -1    22    
BUS3         :BUS3:PARallel:BUS?                                 decode3            8458   -1    23    
BUS3         :BUS3:PARallel:WIDTh                                decode3            8459   -1    12    
BUS3         :BUS3:PARallel:WIDTh?                               decode3            8459   -1    13    
BUS3         :BUS3:PARallel:BITX                                 decode3            8460   -1    12    
BUS3         :BUS3:PARallel:BITX?                                decode3            8460   -1    13    
BUS3         :BUS3:PARallel:SOURce                               decode3            8461   -1    24    
BUS3         :BUS3:PARallel:SOURce?                              decode3            8461   -1    25    
BUS3         :BUS3:PARallel:POLarity                             decode3            8467   -1    26    
BUS3         :BUS3:PARallel:POLarity?                            decode3            8467   -1    27    
BUS3         :BUS3:PARallel:NREJect                              decode3            8462   -1    2     
BUS3         :BUS3:PARallel:NREJect?                             decode3            8462   -1    3     
BUS3         :BUS3:PARallel:NRTime                               decode3            8465   -1    28    
BUS3         :BUS3:PARallel:NRTime?                              decode3            8465   -1    29    
BUS3         :BUS3:RS232:TX                                      decode3            8486   -1    18    
BUS3         :BUS3:RS232:TX?                                     decode3            8486   -1    19    
BUS3         :BUS3:RS232:RX                                      decode3            8487   -1    18    
BUS3         :BUS3:RS232:RX?                                     decode3            8487   -1    19    
BUS3         :BUS3:RS232:POLarity                                decode3            8490   -1    30    
BUS3         :BUS3:RS232:POLarity?                               decode3            8490   -1    31    
BUS3         :BUS3:RS232:ENDian                                  decode3            8495   -1    32    
BUS3         :BUS3:RS232:ENDian?                                 decode3            8495   -1    33    
BUS3         :BUS3:RS232:BAUD                                    decode3            8481   -1    12     bps 
BUS3         :BUS3:RS232:BAUD?                                   decode3            8481   -1    13     bps 
BUS3         :BUS3:RS232:BUSer                                   decode3            8481   -1    12     bps 
BUS3         :BUS3:RS232:BUSer?                                  decode3            8481   -1    13     bps 
BUS3         :BUS3:RS232:DBITs                                   decode3            8491   -1    34     bps 
BUS3         :BUS3:RS232:DBITs?                                  decode3            8491   -1    35     bps 
BUS3         :BUS3:RS232:SBITs                                   decode3            8492   -1    36     bps 
BUS3         :BUS3:RS232:SBITs?                                  decode3            8492   -1    37     bps 
BUS3         :BUS3:RS232:PARity                                  decode3            8493   -1    38     bps 
BUS3         :BUS3:RS232:PARity?                                 decode3            8493   -1    39     bps 
BUS3         :BUS3:RS232:PACKet                                  decode3            8494   -1    2      bps 
BUS3         :BUS3:RS232:PACKet?                                 decode3            8494   -1    3      bps 
BUS3         :BUS3:RS232:PEND                                    decode3            8496   -1    40     bps 
BUS3         :BUS3:RS232:PEND?                                   decode3            8496   -1    41     bps 
BUS3         :BUS3:IIC:SCLK:SOURce                               decode3            8498   -1    24     bps 
BUS3         :BUS3:IIC:SCLK:SOURce?                              decode3            8498   -1    25     bps 
BUS3         :BUS3:IIC:SDA:SOURce                                decode3            8499   -1    24     bps 
BUS3         :BUS3:IIC:SDA:SOURce?                               decode3            8499   -1    25     bps 
BUS3         :BUS3:IIC:ADDRess                                   decode3            8503   -1    42     bps 
BUS3         :BUS3:IIC:ADDRess?                                  decode3            8503   -1    43     bps 
BUS3         :BUS3:SPI:SCLK:SOURce                               decode3            8509   -1    24     bps 
BUS3         :BUS3:SPI:SCLK:SOURce?                              decode3            8509   -1    25     bps 
BUS3         :BUS3:SPI:SCLK:SLOPe                                decode3            8516   -1    30     bps 
BUS3         :BUS3:SPI:SCLK:SLOPe?                               decode3            8516   -1    31     bps 
BUS3         :BUS3:SPI:MISO:SOURce                               decode3            8510   -1    18     bps 
BUS3         :BUS3:SPI:MISO:SOURce?                              decode3            8510   -1    19     bps 
BUS3         :BUS3:SPI:MISO:POLarity                             decode3            8517   -1    44     bps 
BUS3         :BUS3:SPI:MISO:POLarity?                            decode3            8517   -1    45     bps 
BUS3         :BUS3:SPI:MOSI:SOURce                               decode3            8511   -1    18     bps 
BUS3         :BUS3:SPI:MOSI:SOURce?                              decode3            8511   -1    19     bps 
BUS3         :BUS3:SPI:MOSI:POLarity                             decode3            8517   -1    44     bps 
BUS3         :BUS3:SPI:MOSI:POLarity?                            decode3            8517   -1    45     bps 
BUS3         :BUS3:SPI:DBITs                                     decode3            8520   -1    12     bps 
BUS3         :BUS3:SPI:DBITs?                                    decode3            8520   -1    13     bps 
BUS3         :BUS3:SPI:ENDian                                    decode3            8521   -1    46     bps 
BUS3         :BUS3:SPI:ENDian?                                   decode3            8521   -1    47     bps 
BUS3         :BUS3:SPI:MODE                                      decode3            8507   -1    48     bps 
BUS3         :BUS3:SPI:MODE?                                     decode3            8507   -1    49     bps 
BUS3         :BUS3:SPI:TIMeout:TIME                              decode3            8519   -1    28     s 
BUS3         :BUS3:SPI:TIMeout:TIME?                             decode3            8519   -1    29     s 
BUS3         :BUS3:SPI:SS:SOURce                                 decode3            8508   -1    24     s 
BUS3         :BUS3:SPI:SS:SOURce?                                decode3            8508   -1    25     s 
BUS3         :BUS3:SPI:SS:POLarity                               decode3            8518   -1    44     s 
BUS3         :BUS3:SPI:SS:POLarity?                              decode3            8518   -1    45     s 
BUS3         :BUS3:CAN:SOURce                                    decode3            8532   -1    24     s 
BUS3         :BUS3:CAN:SOURce?                                   decode3            8532   -1    25     s 
BUS3         :BUS3:CAN:STYPe                                     decode3            8530   -1    50     s 
BUS3         :BUS3:CAN:STYPe?                                    decode3            8530   -1    51     s 
BUS3         :BUS3:CAN:BAUD                                      decode3            8534   -1    12     bs 
BUS3         :BUS3:CAN:BAUD?                                     decode3            8534   -1    13     bs 
BUS3         :BUS3:CAN:BUSer                                     decode3            8534   -1    12     bs 
BUS3         :BUS3:CAN:BUSer?                                    decode3            8534   -1    13     bs 
BUS3         :BUS3:CAN:SPOint                                    decode3            8538   -1    12     bs 
BUS3         :BUS3:CAN:SPOint?                                   decode3            8538   -1    13     bs 
BUS3         :BUS3:FLEXray:BAUD                                  decode3            8542   -1    12     bs 
BUS3         :BUS3:FLEXray:BAUD?                                 decode3            8542   -1    13     bs 
BUS3         :BUS3:FLEXray:SOURce                                decode3            8540   -1    24     bs 
BUS3         :BUS3:FLEXray:SOURce?                               decode3            8540   -1    25     bs 
BUS3         :BUS3:FLEXray:SPOint                                decode3            8544   -1    12     bs 
BUS3         :BUS3:FLEXray:SPOint?                               decode3            8544   -1    13     bs 
BUS3         :BUS3:FLEXray:STYPe                                 decode3            8545   -1    52     bs 
BUS3         :BUS3:FLEXray:STYPe?                                decode3            8545   -1    53     bs 
BUS3         :BUS3:LIN:BAUD                                      decode3            8525   -1    12     bs 
BUS3         :BUS3:LIN:BAUD?                                     decode3            8525   -1    13     bs 
BUS3         :BUS3:LIN:BUSer                                     decode3            8525   -1    12     bs 
BUS3         :BUS3:LIN:BUSer?                                    decode3            8525   -1    13     bs 
BUS3         :BUS3:LIN:IDFormat                                  decode3            8527   -1    54     bs 
BUS3         :BUS3:LIN:IDFormat?                                 decode3            8527   -1    55     bs 
BUS3         :BUS3:LIN:POLarity                                  decode3            8529   -1    2      bs 
BUS3         :BUS3:LIN:POLarity?                                 decode3            8529   -1    3      bs 
BUS3         :BUS3:LIN:SOURce                                    decode3            8522   -1    24     bs 
BUS3         :BUS3:LIN:SOURce?                                   decode3            8522   -1    25     bs 
BUS3         :BUS3:LIN:STANdard                                  decode3            8528   -1    56     bs 
BUS3         :BUS3:LIN:STANdard?                                 decode3            8528   -1    57     bs 
BUS3         :BUS3:IIS:SOURce:CLOCk                              decode3            8549   -1    24     bs 
BUS3         :BUS3:IIS:SOURce:CLOCk?                             decode3            8549   -1    25     bs 
BUS3         :BUS3:IIS:SOURce:DATA                               decode3            8551   -1    24     bs 
BUS3         :BUS3:IIS:SOURce:DATA?                              decode3            8551   -1    25     bs 
BUS3         :BUS3:IIS:SOURce:WSELect                            decode3            8550   -1    24     bs 
BUS3         :BUS3:IIS:SOURce:WSELect?                           decode3            8550   -1    25     bs 
BUS3         :BUS3:IIS:ALIGnment                                 decode3            8558   -1    58     bs 
BUS3         :BUS3:IIS:ALIGnment?                                decode3            8558   -1    59     bs 
BUS3         :BUS3:IIS:CLOCk:SLOPe                               decode3            8555   -1    60     bs 
BUS3         :BUS3:IIS:CLOCk:SLOPe?                              decode3            8555   -1    61     bs 
BUS3         :BUS3:IIS:RWIDth                                    decode3            8556   -1    12     bs 
BUS3         :BUS3:IIS:RWIDth?                                   decode3            8556   -1    13     bs 
BUS3         :BUS3:M1553:SOURce                                  decode3            8563   -1    62     bs 
BUS3         :BUS3:M1553:SOURce?                                 decode3            8563   -1    63     bs 
BUS4         :BUS4:MODE                                          decode4            8449   -1    0     
BUS4         :BUS4:MODE?                                         decode4            8449   -1    1     
BUS4         :BUS4:DISPlay                                       decode4            8450   -1    2     
BUS4         :BUS4:DISPlay?                                      decode4            8450   -1    3     
BUS4         :BUS4:FORMat                                        decode4            8471   -1    4     
BUS4         :BUS4:FORMat?                                       decode4            8471   -1    5     
BUS4         :BUS4:EVENt                                         decode4            8475   -1    2     
BUS4         :BUS4:EVENt?                                        decode4            8475   -1    3     
BUS4         :BUS4:EVENt:FORMat                                  decode4            8478   -1    6     
BUS4         :BUS4:EVENt:FORMat?                                 decode4            8478   -1    7     
BUS4         :BUS4:EVENt:VIEW                                    decode4            8480   -1    8     
BUS4         :BUS4:EVENt:VIEW?                                   decode4            8480   -1    9     
BUS4         :BUS4:LABel                                         decode4            8473   -1    2     
BUS4         :BUS4:LABel?                                        decode4            8473   -1    3     
BUS4         :BUS4:EEXPort                                       decode4            16     -1    10    
BUS4         :BUS4:DATA?                                         decode4            14     -1    11    
BUS4         :BUS4:POSition                                      decode4            17     -1    12    
BUS4         :BUS4:POSition?                                     decode4            8472   -1    13    
BUS4         :BUS4:THReshold                                     decode4            5      -1    15    
BUS4         :BUS4:THReshold?                                    decode4            5      -1    17    
BUS4         :BUS4:PARallel:CLK                                  decode4            8453   -1    18    
BUS4         :BUS4:PARallel:CLK?                                 decode4            8453   -1    19    
BUS4         :BUS4:PARallel:SLOPe                                decode4            8454   -1    20    
BUS4         :BUS4:PARallel:SLOPe?                               decode4            8454   -1    21    
BUS4         :BUS4:PARallel:BUS                                  decode4            8458   -1    22    
BUS4         :BUS4:PARallel:BUS?                                 decode4            8458   -1    23    
BUS4         :BUS4:PARallel:WIDTh                                decode4            8459   -1    12    
BUS4         :BUS4:PARallel:WIDTh?                               decode4            8459   -1    13    
BUS4         :BUS4:PARallel:BITX                                 decode4            8460   -1    12    
BUS4         :BUS4:PARallel:BITX?                                decode4            8460   -1    13    
BUS4         :BUS4:PARallel:SOURce                               decode4            8461   -1    24    
BUS4         :BUS4:PARallel:SOURce?                              decode4            8461   -1    25    
BUS4         :BUS4:PARallel:POLarity                             decode4            8467   -1    26    
BUS4         :BUS4:PARallel:POLarity?                            decode4            8467   -1    27    
BUS4         :BUS4:PARallel:NREJect                              decode4            8462   -1    2     
BUS4         :BUS4:PARallel:NREJect?                             decode4            8462   -1    3     
BUS4         :BUS4:PARallel:NRTime                               decode4            8465   -1    28    
BUS4         :BUS4:PARallel:NRTime?                              decode4            8465   -1    29    
BUS4         :BUS4:RS232:TX                                      decode4            8486   -1    18    
BUS4         :BUS4:RS232:TX?                                     decode4            8486   -1    19    
BUS4         :BUS4:RS232:RX                                      decode4            8487   -1    18    
BUS4         :BUS4:RS232:RX?                                     decode4            8487   -1    19    
BUS4         :BUS4:RS232:POLarity                                decode4            8490   -1    30    
BUS4         :BUS4:RS232:POLarity?                               decode4            8490   -1    31    
BUS4         :BUS4:RS232:ENDian                                  decode4            8495   -1    32    
BUS4         :BUS4:RS232:ENDian?                                 decode4            8495   -1    33    
BUS4         :BUS4:RS232:BAUD                                    decode4            8481   -1    12     bps 
BUS4         :BUS4:RS232:BAUD?                                   decode4            8481   -1    13     bps 
BUS4         :BUS4:RS232:BUSer                                   decode4            8481   -1    12     bps 
BUS4         :BUS4:RS232:BUSer?                                  decode4            8481   -1    13     bps 
BUS4         :BUS4:RS232:DBITs                                   decode4            8491   -1    34     bps 
BUS4         :BUS4:RS232:DBITs?                                  decode4            8491   -1    35     bps 
BUS4         :BUS4:RS232:SBITs                                   decode4            8492   -1    36     bps 
BUS4         :BUS4:RS232:SBITs?                                  decode4            8492   -1    37     bps 
BUS4         :BUS4:RS232:PARity                                  decode4            8493   -1    38     bps 
BUS4         :BUS4:RS232:PARity?                                 decode4            8493   -1    39     bps 
BUS4         :BUS4:RS232:PACKet                                  decode4            8494   -1    2      bps 
BUS4         :BUS4:RS232:PACKet?                                 decode4            8494   -1    3      bps 
BUS4         :BUS4:RS232:PEND                                    decode4            8496   -1    40     bps 
BUS4         :BUS4:RS232:PEND?                                   decode4            8496   -1    41     bps 
BUS4         :BUS4:IIC:SCLK:SOURce                               decode4            8498   -1    24     bps 
BUS4         :BUS4:IIC:SCLK:SOURce?                              decode4            8498   -1    25     bps 
BUS4         :BUS4:IIC:SDA:SOURce                                decode4            8499   -1    24     bps 
BUS4         :BUS4:IIC:SDA:SOURce?                               decode4            8499   -1    25     bps 
BUS4         :BUS4:IIC:ADDRess                                   decode4            8503   -1    42     bps 
BUS4         :BUS4:IIC:ADDRess?                                  decode4            8503   -1    43     bps 
BUS4         :BUS4:SPI:SCLK:SOURce                               decode4            8509   -1    24     bps 
BUS4         :BUS4:SPI:SCLK:SOURce?                              decode4            8509   -1    25     bps 
BUS4         :BUS4:SPI:SCLK:SLOPe                                decode4            8516   -1    30     bps 
BUS4         :BUS4:SPI:SCLK:SLOPe?                               decode4            8516   -1    31     bps 
BUS4         :BUS4:SPI:MISO:SOURce                               decode4            8510   -1    18     bps 
BUS4         :BUS4:SPI:MISO:SOURce?                              decode4            8510   -1    19     bps 
BUS4         :BUS4:SPI:MISO:POLarity                             decode4            8517   -1    44     bps 
BUS4         :BUS4:SPI:MISO:POLarity?                            decode4            8517   -1    45     bps 
BUS4         :BUS4:SPI:MOSI:SOURce                               decode4            8511   -1    18     bps 
BUS4         :BUS4:SPI:MOSI:SOURce?                              decode4            8511   -1    19     bps 
BUS4         :BUS4:SPI:MOSI:POLarity                             decode4            8517   -1    44     bps 
BUS4         :BUS4:SPI:MOSI:POLarity?                            decode4            8517   -1    45     bps 
BUS4         :BUS4:SPI:DBITs                                     decode4            8520   -1    12     bps 
BUS4         :BUS4:SPI:DBITs?                                    decode4            8520   -1    13     bps 
BUS4         :BUS4:SPI:ENDian                                    decode4            8521   -1    46     bps 
BUS4         :BUS4:SPI:ENDian?                                   decode4            8521   -1    47     bps 
BUS4         :BUS4:SPI:MODE                                      decode4            8507   -1    48     bps 
BUS4         :BUS4:SPI:MODE?                                     decode4            8507   -1    49     bps 
BUS4         :BUS4:SPI:TIMeout:TIME                              decode4            8519   -1    28     s 
BUS4         :BUS4:SPI:TIMeout:TIME?                             decode4            8519   -1    29     s 
BUS4         :BUS4:SPI:SS:SOURce                                 decode4            8508   -1    24     s 
BUS4         :BUS4:SPI:SS:SOURce?                                decode4            8508   -1    25     s 
BUS4         :BUS4:SPI:SS:POLarity                               decode4            8518   -1    44     s 
BUS4         :BUS4:SPI:SS:POLarity?                              decode4            8518   -1    45     s 
BUS4         :BUS4:CAN:SOURce                                    decode4            8532   -1    24     s 
BUS4         :BUS4:CAN:SOURce?                                   decode4            8532   -1    25     s 
BUS4         :BUS4:CAN:STYPe                                     decode4            8530   -1    50     s 
BUS4         :BUS4:CAN:STYPe?                                    decode4            8530   -1    51     s 
BUS4         :BUS4:CAN:BAUD                                      decode4            8534   -1    12     bs 
BUS4         :BUS4:CAN:BAUD?                                     decode4            8534   -1    13     bs 
BUS4         :BUS4:CAN:BUSer                                     decode4            8534   -1    12     bs 
BUS4         :BUS4:CAN:BUSer?                                    decode4            8534   -1    13     bs 
BUS4         :BUS4:CAN:SPOint                                    decode4            8538   -1    12     bs 
BUS4         :BUS4:CAN:SPOint?                                   decode4            8538   -1    13     bs 
BUS4         :BUS4:FLEXray:BAUD                                  decode4            8542   -1    12     bs 
BUS4         :BUS4:FLEXray:BAUD?                                 decode4            8542   -1    13     bs 
BUS4         :BUS4:FLEXray:SOURce                                decode4            8540   -1    24     bs 
BUS4         :BUS4:FLEXray:SOURce?                               decode4            8540   -1    25     bs 
BUS4         :BUS4:FLEXray:SPOint                                decode4            8544   -1    12     bs 
BUS4         :BUS4:FLEXray:SPOint?                               decode4            8544   -1    13     bs 
BUS4         :BUS4:FLEXray:STYPe                                 decode4            8545   -1    52     bs 
BUS4         :BUS4:FLEXray:STYPe?                                decode4            8545   -1    53     bs 
BUS4         :BUS4:LIN:BAUD                                      decode4            8525   -1    12     bs 
BUS4         :BUS4:LIN:BAUD?                                     decode4            8525   -1    13     bs 
BUS4         :BUS4:LIN:BUSer                                     decode4            8525   -1    12     bs 
BUS4         :BUS4:LIN:BUSer?                                    decode4            8525   -1    13     bs 
BUS4         :BUS4:LIN:IDFormat                                  decode4            8527   -1    54     bs 
BUS4         :BUS4:LIN:IDFormat?                                 decode4            8527   -1    55     bs 
BUS4         :BUS4:LIN:POLarity                                  decode4            8529   -1    2      bs 
BUS4         :BUS4:LIN:POLarity?                                 decode4            8529   -1    3      bs 
BUS4         :BUS4:LIN:SOURce                                    decode4            8522   -1    24     bs 
BUS4         :BUS4:LIN:SOURce?                                   decode4            8522   -1    25     bs 
BUS4         :BUS4:LIN:STANdard                                  decode4            8528   -1    56     bs 
BUS4         :BUS4:LIN:STANdard?                                 decode4            8528   -1    57     bs 
BUS4         :BUS4:IIS:SOURce:CLOCk                              decode4            8549   -1    24     bs 
BUS4         :BUS4:IIS:SOURce:CLOCk?                             decode4            8549   -1    25     bs 
BUS4         :BUS4:IIS:SOURce:DATA                               decode4            8551   -1    24     bs 
BUS4         :BUS4:IIS:SOURce:DATA?                              decode4            8551   -1    25     bs 
BUS4         :BUS4:IIS:SOURce:WSELect                            decode4            8550   -1    24     bs 
BUS4         :BUS4:IIS:SOURce:WSELect?                           decode4            8550   -1    25     bs 
BUS4         :BUS4:IIS:ALIGnment                                 decode4            8558   -1    58     bs 
BUS4         :BUS4:IIS:ALIGnment?                                decode4            8558   -1    59     bs 
BUS4         :BUS4:IIS:CLOCk:SLOPe                               decode4            8555   -1    60     bs 
BUS4         :BUS4:IIS:CLOCk:SLOPe?                              decode4            8555   -1    61     bs 
BUS4         :BUS4:IIS:RWIDth                                    decode4            8556   -1    12     bs 
BUS4         :BUS4:IIS:RWIDth?                                   decode4            8556   -1    13     bs 
BUS4         :BUS4:M1553:SOURce                                  decode4            8563   -1    62     bs 
BUS4         :BUS4:M1553:SOURce?                                 decode4            8563   -1    63     bs 
CALibration  :CALibration:ENTer                                  selfcal            12     -1    0     
CALibration  :CALibration:EXIT                                   selfcal            12     -1    0     
CALibration  :CALibration:STATus?                                selfcal            14     -1    0     
CALibration  :CALibration:COMPlete?                              selfcal            57     -1    2     
CALibration  :CALibration:AFE:PATH                               selfcal            15     -1    3     
CALibration  :CALibration:AFE:K                                  selfcal            16     -1    4     
CALibration  :CALibration:AFE:K?                                 selfcal            17     -1    0     
CALibration  :CALibration:AFE:KX                                 selfcal            18     -1    5     
CALibration  :CALibration:AFE:KX?                                selfcal            19     -1    4     
CALibration  :CALibration:AFE:ZERO                               selfcal            20     -1    0     
CALibration  :CALibration:AFE:ZERO?                              selfcal            21     -1    0     
CALibration  :CALibration:AFE:LSB                                selfcal            22     -1    5     
CALibration  :CALibration:AFE:LSB?                               selfcal            23     -1    3     
CALibration  :CALibration:AFE:REG                                selfcal            24     -1    4     
CALibration  :CALibration:AFE:REG?                               selfcal            25     -1    4     
CALibration  :CALibration:AFE:CFGM                               selfcal            27     -1    7     
CALibration  :CALibration:AFE:CMT                                selfcal            32     -1    4     
CALibration  :CALibration:AFE:CMT?                               selfcal            32     -1    1     
CALibration  :CALibration:AFE:RC                                 selfcal            33     -1    4     
CALibration  :CALibration:AFE:R?                                 selfcal            34     -1    4     
CALibration  :CALibration:AFE:C?                                 selfcal            35     -1    4     
CALibration  :CALibration:AFE:VPP?                               selfcal            28     -1    0     
CALibration  :CALibration:AFE:FAVG?                              selfcal            31     -1    0     
CALibration  :CALibration:AFE:AVG?                               selfcal            30     -1    0     
CALibration  :CALibration:AFE:FPP?                               selfcal            29     -1    0     
CALibration  :CALibration:AFE:osel                               selfcal            36     -1    4     
CALibration  :CALibration:AFE:dsel                               selfcal            37     -1    4     
CALibration  :CALibration:AFE:BHIZamp                            selfcal            38     -1    0     
CALibration  :CALibration:AFE:SHIZamp                            selfcal            39     -1    0     
CALibration  :CALibration:AFE:AZVos                              selfcal            40     -1    4     
CALibration  :CALibration:DAC                                    selfcal            26     -1    4     
CALibration  :CALibration:SAVE                                   selfcal            2      -1    9     
CALibration  :CALibration:LOAD                                   selfcal            3      -1    9     
CALibration  :CALibration:DELay                                  selfcal            43     -1    9     
CALibration  :CALibration:DELay?                                 selfcal            43     -1    2     
CALibration  :CALibration:PLL:MASTer:OUTPut                      selfcal            48     -1    7     
CALibration  :CALibration:PLL:MASTer:REG                         selfcal            49     -1    4     
CALibration  :CALibration:PLL:MASTer:CFG                         selfcal            50     -1    10    
CALibration  :CALibration:PLL:MASTer:CFG?                        selfcal            50     -1    11    
CALibration  :CALibration:PLL:SLAVe:OUTPut                       selfcal            51     -1    7     
CALibration  :CALibration:PLL:SLAVe:REG                          selfcal            52     -1    4     
CALibration  :CALibration:PLL:SLAVe:CFG                          selfcal            53     -1    10    
CALibration  :CALibration:PLL:SLAVe:CFG?                         selfcal            53     -1    11    
CALibration  :CALibration:STARt                                  selfcal            2305   -1    11    
CALibration  :CALibration:QUIT                                   selfcal            2306   -1    11    
CALibration  :CALibration:DATE?                                  selfcal            54     -1    12    
CALibration  :CALibration:TIME?                                  selfcal            55     -1    12    
CALibration  :CALibration:LA                                     selfcal            60     -1    12    
CALibration  :CALibration:LA?                                    selfcal            60     -1    2     
CALibration  :CALibration:LA:PATTern?                            selfcal            61     -1    1     
CALibration  :CALibration:LAData?                                selfcal            62     -1    12    
CALibration  :CALibration:ADC:BWTRim                             selfcal            63     -1    4     
CALibration  :CALibration:ADC:BWTRim?                            selfcal            63     -1    1     
CHANnel1     :CHANnel1:BWLimit                                   chan1              771    -1    0     
CHANnel1     :CHANnel1:BWLimit?                                  chan1              771    -1    1     
CHANnel1     :CHANnel1:COUPling                                  chan1              770    -1    2     
CHANnel1     :CHANnel1:COUPling?                                 chan1              770    -1    3     
CHANnel1     :CHANnel1:DISPlay                                   chan1              769    -1    4     
CHANnel1     :CHANnel1:DISPlay?                                  chan1              769    -1    5     
CHANnel1     :CHANnel1:INVert                                    chan1              774    -1    4     
CHANnel1     :CHANnel1:INVert?                                   chan1              774    -1    5     
CHANnel1     :CHANnel1:OFFSet                                    chan1              27     -1    6      V 
CHANnel1     :CHANnel1:OFFSet?                                   chan1              27     -1    7      V 
CHANnel1     :CHANnel1:SCALe                                     chan1              28     -1    6      Vdiv 
CHANnel1     :CHANnel1:SCALe?                                    chan1              28     -1    7      Vdiv 
CHANnel1     :CHANnel1:UNITs                                     chan1              773    -1    8      Vdiv 
CHANnel1     :CHANnel1:UNITs?                                    chan1              773    -1    9      Vdiv 
CHANnel1     :CHANnel1:VERNier                                   chan1              775    -1    4      Vdiv 
CHANnel1     :CHANnel1:VERNier?                                  chan1              775    -1    5      Vdiv 
CHANnel1     :CHANnel1:TCALibrate                                chan1              777    -1    10     s 
CHANnel1     :CHANnel1:TCALibrate?                               chan1              777    -1    11     s 
CHANnel1     :CHANnel1:IMPedance                                 chan1              787    -1    12     s 
CHANnel1     :CHANnel1:IMPedance?                                chan1              787    -1    13     s 
CHANnel1     :CHANnel1:BVOLtage                                  chan1              791    -1    14     V 
CHANnel1     :CHANnel1:BVOLtage?                                 chan1              791    -1    15     V 
CHANnel1     :CHANnel1:CSTart                                    chan1              793    -1    15     V 
CHANnel1     :CHANnel1:PROBe                                     chan1              772    -1    16     V 
CHANnel1     :CHANnel1:PROBe?                                    chan1              772    -1    17     V 
CHANnel1     :CHANnel1:PROBe:PROT                                chan1              784    -1    18     V 
CHANnel1     :CHANnel1:PROBe:PROT?                               chan1              784    -1    19     V 
CHANnel1     :CHANnel1:PROBe:DELAY                               chan1              785    -1    10     V 
CHANnel1     :CHANnel1:PROBe:DELAY?                              chan1              785    -1    11     V 
CHANnel1     :CHANnel1:PROBe:BIAS                                chan1              791    -1    14     V 
CHANnel1     :CHANnel1:PROBe:BIAS?                               chan1              791    -1    15     V 
CHANnel1     :CHANnel1:PROBe:CALibration                         chan1              793    -1    15     V 
CHANnel1     :CHANnel1:CHCAL                                     chan1              36     -1    10     s 
CHANnel1     :CHANnel1:CHCAL?                                    chan1              36     -1    11     s 
CHANnel2     :CHANnel2:BWLimit                                   chan2              771    -1    0     
CHANnel2     :CHANnel2:BWLimit?                                  chan2              771    -1    1     
CHANnel2     :CHANnel2:COUPling                                  chan2              770    -1    2     
CHANnel2     :CHANnel2:COUPling?                                 chan2              770    -1    3     
CHANnel2     :CHANnel2:DISPlay                                   chan2              769    -1    4     
CHANnel2     :CHANnel2:DISPlay?                                  chan2              769    -1    5     
CHANnel2     :CHANnel2:INVert                                    chan2              774    -1    4     
CHANnel2     :CHANnel2:INVert?                                   chan2              774    -1    5     
CHANnel2     :CHANnel2:OFFSet                                    chan2              27     -1    6      V 
CHANnel2     :CHANnel2:OFFSet?                                   chan2              27     -1    7      V 
CHANnel2     :CHANnel2:SCALe                                     chan2              28     -1    6      Vdiv 
CHANnel2     :CHANnel2:SCALe?                                    chan2              28     -1    7      Vdiv 
CHANnel2     :CHANnel2:UNITs                                     chan2              773    -1    8      Vdiv 
CHANnel2     :CHANnel2:UNITs?                                    chan2              773    -1    9      Vdiv 
CHANnel2     :CHANnel2:VERNier                                   chan2              775    -1    4      Vdiv 
CHANnel2     :CHANnel2:VERNier?                                  chan2              775    -1    5      Vdiv 
CHANnel2     :CHANnel2:TCALibrate                                chan2              777    -1    10     s 
CHANnel2     :CHANnel2:TCALibrate?                               chan2              777    -1    11     s 
CHANnel2     :CHANnel2:IMPedance                                 chan2              787    -1    12     s 
CHANnel2     :CHANnel2:IMPedance?                                chan2              787    -1    13     s 
CHANnel2     :CHANnel2:BVOLtage                                  chan2              791    -1    14     V 
CHANnel2     :CHANnel2:BVOLtage?                                 chan2              791    -1    15     V 
CHANnel2     :CHANnel2:CSTart                                    chan2              793    -1    15     V 
CHANnel2     :CHANnel2:PROBe                                     chan2              772    -1    16     V 
CHANnel2     :CHANnel2:PROBe?                                    chan2              772    -1    17     V 
CHANnel2     :CHANnel2:PROBe:PROT                                chan2              784    -1    18     V 
CHANnel2     :CHANnel2:PROBe:PROT?                               chan2              784    -1    19     V 
CHANnel2     :CHANnel2:PROBe:DELAY                               chan2              785    -1    10     V 
CHANnel2     :CHANnel2:PROBe:DELAY?                              chan2              785    -1    11     V 
CHANnel2     :CHANnel2:PROBe:BIAS                                chan2              791    -1    14     V 
CHANnel2     :CHANnel2:PROBe:BIAS?                               chan2              791    -1    15     V 
CHANnel2     :CHANnel2:PROBe:CALibration                         chan2              793    -1    15     V 
CHANnel2     :CHANnel2:CHCAL                                     chan2              36     -1    10     s 
CHANnel2     :CHANnel2:CHCAL?                                    chan2              36     -1    11     s 
CHANnel3     :CHANnel3:BWLimit                                   chan3              771    -1    0     
CHANnel3     :CHANnel3:BWLimit?                                  chan3              771    -1    1     
CHANnel3     :CHANnel3:COUPling                                  chan3              770    -1    2     
CHANnel3     :CHANnel3:COUPling?                                 chan3              770    -1    3     
CHANnel3     :CHANnel3:DISPlay                                   chan3              769    -1    4     
CHANnel3     :CHANnel3:DISPlay?                                  chan3              769    -1    5     
CHANnel3     :CHANnel3:INVert                                    chan3              774    -1    4     
CHANnel3     :CHANnel3:INVert?                                   chan3              774    -1    5     
CHANnel3     :CHANnel3:OFFSet                                    chan3              27     -1    6      V 
CHANnel3     :CHANnel3:OFFSet?                                   chan3              27     -1    7      V 
CHANnel3     :CHANnel3:SCALe                                     chan3              28     -1    6      Vdiv 
CHANnel3     :CHANnel3:SCALe?                                    chan3              28     -1    7      Vdiv 
CHANnel3     :CHANnel3:UNITs                                     chan3              773    -1    8      Vdiv 
CHANnel3     :CHANnel3:UNITs?                                    chan3              773    -1    9      Vdiv 
CHANnel3     :CHANnel3:VERNier                                   chan3              775    -1    4      Vdiv 
CHANnel3     :CHANnel3:VERNier?                                  chan3              775    -1    5      Vdiv 
CHANnel3     :CHANnel3:TCALibrate                                chan3              777    -1    10     s 
CHANnel3     :CHANnel3:TCALibrate?                               chan3              777    -1    11     s 
CHANnel3     :CHANnel3:IMPedance                                 chan3              787    -1    12     s 
CHANnel3     :CHANnel3:IMPedance?                                chan3              787    -1    13     s 
CHANnel3     :CHANnel3:BVOLtage                                  chan3              791    -1    14     V 
CHANnel3     :CHANnel3:BVOLtage?                                 chan3              791    -1    15     V 
CHANnel3     :CHANnel3:CSTart                                    chan3              793    -1    15     V 
CHANnel3     :CHANnel3:PROBe                                     chan3              772    -1    16     V 
CHANnel3     :CHANnel3:PROBe?                                    chan3              772    -1    17     V 
CHANnel3     :CHANnel3:PROBe:PROT                                chan3              784    -1    18     V 
CHANnel3     :CHANnel3:PROBe:PROT?                               chan3              784    -1    19     V 
CHANnel3     :CHANnel3:PROBe:DELAY                               chan3              785    -1    10     V 
CHANnel3     :CHANnel3:PROBe:DELAY?                              chan3              785    -1    11     V 
CHANnel3     :CHANnel3:PROBe:BIAS                                chan3              791    -1    14     V 
CHANnel3     :CHANnel3:PROBe:BIAS?                               chan3              791    -1    15     V 
CHANnel3     :CHANnel3:PROBe:CALibration                         chan3              793    -1    15     V 
CHANnel3     :CHANnel3:CHCAL                                     chan3              36     -1    10     s 
CHANnel3     :CHANnel3:CHCAL?                                    chan3              36     -1    11     s 
CHANnel4     :CHANnel4:BWLimit                                   chan4              771    -1    0     
CHANnel4     :CHANnel4:BWLimit?                                  chan4              771    -1    1     
CHANnel4     :CHANnel4:COUPling                                  chan4              770    -1    2     
CHANnel4     :CHANnel4:COUPling?                                 chan4              770    -1    3     
CHANnel4     :CHANnel4:DISPlay                                   chan4              769    -1    4     
CHANnel4     :CHANnel4:DISPlay?                                  chan4              769    -1    5     
CHANnel4     :CHANnel4:INVert                                    chan4              774    -1    4     
CHANnel4     :CHANnel4:INVert?                                   chan4              774    -1    5     
CHANnel4     :CHANnel4:OFFSet                                    chan4              27     -1    6      V 
CHANnel4     :CHANnel4:OFFSet?                                   chan4              27     -1    7      V 
CHANnel4     :CHANnel4:SCALe                                     chan4              28     -1    6      Vdiv 
CHANnel4     :CHANnel4:SCALe?                                    chan4              28     -1    7      Vdiv 
CHANnel4     :CHANnel4:UNITs                                     chan4              773    -1    8      Vdiv 
CHANnel4     :CHANnel4:UNITs?                                    chan4              773    -1    9      Vdiv 
CHANnel4     :CHANnel4:VERNier                                   chan4              775    -1    4      Vdiv 
CHANnel4     :CHANnel4:VERNier?                                  chan4              775    -1    5      Vdiv 
CHANnel4     :CHANnel4:TCALibrate                                chan4              777    -1    10     s 
CHANnel4     :CHANnel4:TCALibrate?                               chan4              777    -1    11     s 
CHANnel4     :CHANnel4:IMPedance                                 chan4              787    -1    12     s 
CHANnel4     :CHANnel4:IMPedance?                                chan4              787    -1    13     s 
CHANnel4     :CHANnel4:BVOLtage                                  chan4              791    -1    14     V 
CHANnel4     :CHANnel4:BVOLtage?                                 chan4              791    -1    15     V 
CHANnel4     :CHANnel4:CSTart                                    chan4              793    -1    15     V 
CHANnel4     :CHANnel4:PROBe                                     chan4              772    -1    16     V 
CHANnel4     :CHANnel4:PROBe?                                    chan4              772    -1    17     V 
CHANnel4     :CHANnel4:PROBe:PROT                                chan4              784    -1    18     V 
CHANnel4     :CHANnel4:PROBe:PROT?                               chan4              784    -1    19     V 
CHANnel4     :CHANnel4:PROBe:DELAY                               chan4              785    -1    10     V 
CHANnel4     :CHANnel4:PROBe:DELAY?                              chan4              785    -1    11     V 
CHANnel4     :CHANnel4:PROBe:BIAS                                chan4              791    -1    14     V 
CHANnel4     :CHANnel4:PROBe:BIAS?                               chan4              791    -1    15     V 
CHANnel4     :CHANnel4:PROBe:CALibration                         chan4              793    -1    15     V 
CHANnel4     :CHANnel4:CHCAL                                     chan4              36     -1    10     s 
CHANnel4     :CHANnel4:CHCAL?                                    chan4              36     -1    11     s 
COMMon       :CLS                                                commoncmd          1      -1          
COMMon       :ESE                                                commoncmd          3      -1    0     
COMMon       :ESE?                                               commoncmd          3      -1    1     
COMMon       :ESR?                                               commoncmd          2      -1    1     
COMMon       :IDN?                                               commoncmd          4      -1    2     
COMMon       :OPC                                                commoncmd          6      -1    2     
COMMon       :OPC?                                               commoncmd          6      -1    1     
COMMon       :RCL                                                commoncmd          8      -1    1     
COMMon       :RST                                                commoncmd          9      -1    1     
COMMon       :SAV                                                commoncmd          10     -1    1     
COMMon       :SRE                                                commoncmd          12     -1    0     
COMMon       :SRE?                                               commoncmd          12     -1    1     
COMMon       :STB?                                               commoncmd          11     -1    1     
COMMon       :WAI                                                commoncmd          15     -1    1     
COMMon       :TST?                                               commoncmd          14     -1    3     
COMMon       :TEST?                                              commoncmd          200    -1    4     
COMMon       :GPIB:PARSE:END                                     scpi               10     -1    4     
COUNter      :COUNter:CURRent?                                   counter            3      -1    0      Hz 
COUNter      :COUNter:ENABle                                     counter            3329   1     1      Hz 
COUNter      :COUNter:ENABle?                                    counter            3329   -1    2      Hz 
COUNter      :COUNter:SOURce                                     counter            3330   1     3      Hz 
COUNter      :COUNter:SOURce?                                    counter            3330   -1    4      Hz 
COUNter      :COUNter:MODE                                       counter            3331   1     5      Hz 
COUNter      :COUNter:MODE?                                      counter            3331   -1    6      Hz 
COUNter      :COUNter:NDIGits                                    counter            3332   1     7      Hz 
COUNter      :COUNter:NDIGits?                                   counter            3332   -1    8      Hz 
COUNter      :COUNter:TOTalize:ENABle                            counter            3333   1     1      Hz 
COUNter      :COUNter:TOTalize:ENABle?                           counter            3333   -1    2      Hz 
COUNter      :COUNter:TOTalize:CLEar                             counter            3334   -1    2      Hz 
CURSor       :CURSor:MODE                                        cursor             5377   -1    0     
CURSor       :CURSor:MODE?                                       cursor             5377   -1    1     
CURSor       :CURSor:MANual:TYPE                                 cursor             5378   -1    2     
CURSor       :CURSor:MANual:TYPE?                                cursor             5378   -1    3     
CURSor       :CURSor:MANual:SOURce                               cursor             5380   -1    4     
CURSor       :CURSor:MANual:SOURce?                              cursor             5380   -1    5     
CURSor       :CURSor:MANual:TUNit                                cursor             5381   -1    6     
CURSor       :CURSor:MANual:TUNit?                               cursor             5381   -1    7     
CURSor       :CURSor:MANual:VUNit                                cursor             5386   -1    8     
CURSor       :CURSor:MANual:VUNit?                               cursor             5386   -1    9     
CURSor       :CURSor:MANual:CAX                                  cursor             5382   -1    10    
CURSor       :CURSor:MANual:CAX?                                 cursor             5382   -1    11    
CURSor       :CURSor:MANual:CBX                                  cursor             5383   -1    10    
CURSor       :CURSor:MANual:CBX?                                 cursor             5383   -1    11    
CURSor       :CURSor:MANual:CAY                                  cursor             5387   -1    10    
CURSor       :CURSor:MANual:CAY?                                 cursor             5387   -1    11    
CURSor       :CURSor:MANual:CBY                                  cursor             5388   -1    10    
CURSor       :CURSor:MANual:CBY?                                 cursor             5388   -1    11    
CURSor       :CURSor:MANual:AXValue?                             cursor             1      -1    12    
CURSor       :CURSor:MANual:BXValue?                             cursor             3      -1    12    
CURSor       :CURSor:MANual:AYValue?                             cursor             2      -1    12    
CURSor       :CURSor:MANual:BYValue?                             cursor             4      -1    12    
CURSor       :CURSor:MANual:XDELta?                              cursor             5      -1    12    
CURSor       :CURSor:MANual:IXDelta?                             cursor             7      -1    12    
CURSor       :CURSor:MANual:YDELta?                              cursor             6      -1    12    
CURSor       :CURSor:TRACk:SOURce1                               cursor             5392   -1    13    
CURSor       :CURSor:TRACk:SOURce1?                              cursor             5392   -1    14    
CURSor       :CURSor:TRACk:SOURce2                               cursor             5393   -1    13    
CURSor       :CURSor:TRACk:SOURce2?                              cursor             5393   -1    14    
CURSor       :CURSor:TRACk:CAX                                   cursor             5394   -1    10    
CURSor       :CURSor:TRACk:CAX?                                  cursor             5394   -1    11    
CURSor       :CURSor:TRACk:CBX                                   cursor             5395   -1    10    
CURSor       :CURSor:TRACk:CBX?                                  cursor             5395   -1    11    
CURSor       :CURSor:TRACk:CAY?                                  cursor             91     -1    11    
CURSor       :CURSor:TRACk:CBY?                                  cursor             92     -1    11    
CURSor       :CURSor:TRACk:AXValue?                              cursor             12     -1    12    
CURSor       :CURSor:TRACk:AYValue?                              cursor             13     -1    12    
CURSor       :CURSor:TRACk:BXValue?                              cursor             14     -1    12    
CURSor       :CURSor:TRACk:BYValue?                              cursor             15     -1    12    
CURSor       :CURSor:TRACk:XDELta?                               cursor             16     -1    12    
CURSor       :CURSor:TRACk:YDELta?                               cursor             17     -1    12    
CURSor       :CURSor:TRACk:IXDelta?                              cursor             18     -1    12    
CURSor       :CURSor:XY:AX                                       cursor             5399   -1    10    
CURSor       :CURSor:XY:AX?                                      cursor             5399   -1    11    
CURSor       :CURSor:XY:BX                                       cursor             5400   -1    10    
CURSor       :CURSor:XY:BX?                                      cursor             5400   -1    11    
CURSor       :CURSor:XY:AY                                       cursor             5401   -1    10    
CURSor       :CURSor:XY:AY?                                      cursor             5401   -1    11    
CURSor       :CURSor:XY:BY                                       cursor             5402   -1    10    
CURSor       :CURSor:XY:BY?                                      cursor             5402   -1    11    
CURSor       :CURSor:XY:AXValue?                                 cursor             29     -1    12    
CURSor       :CURSor:XY:AYValue?                                 cursor             30     -1    12    
CURSor       :CURSor:XY:BXValue?                                 cursor             31     -1    12    
CURSor       :CURSor:XY:BYValue?                                 cursor             32     -1    12    
DISPlay      :DISPlay:CLEar                                      display            11529  -1          
DISPlay      :DISPlay:TYPE                                       display            11521  -1    0     
DISPlay      :DISPlay:TYPE?                                      display            11521  -1    1     
DISPlay      :DISPlay:GRADing:TIME                               display            11522  -1    2      s 
DISPlay      :DISPlay:GRADing:TIME?                              display            11522  -1    3      s 
DISPlay      :DISPlay:WBRightness                                display            11523  -1    4      s 
DISPlay      :DISPlay:WBRightness?                               display            11523  -1    5      s 
DISPlay      :DISPlay:GRID                                       display            11524  -1    6      s 
DISPlay      :DISPlay:GRID?                                      display            11524  -1    7      s 
DISPlay      :DISPlay:GBRightness                                display            11525  -1    4      s 
DISPlay      :DISPlay:GBRightness?                               display            11525  -1    5      s 
DISPlay      :DISPlay:SNAP?                                      storage            9520   0     9      s 
DISPlay      :DISPlay:PULL?                                      storage            9522   0     11     s 
DISPlay      :DISPlay:DATA?                                      storage            9520   -1    8      s 
DISPlay      :DISPlay:RULers                                     display            11526  -1    12     s 
DISPlay      :DISPlay:RULers?                                    display            11526  -1    13     s 
DISPlay      :DISPlay:VDIV                                       display            11528  -1    12     s 
DISPlay      :DISPlay:VDIV?                                      display            11528  -1    13     s 
DISPlay      :DISPlay:COLor                                      display            11530  -1    12     s 
DISPlay      :DISPlay:COLor?                                     display            11530  -1    13     s 
DVM          :DVM:CURRent?                                       DVM                7      -1    0     
DVM          :DVM:ENABle                                         DVM                3841   1     1     
DVM          :DVM:ENABle?                                        DVM                3841   -1    2     
DVM          :DVM:SOURce                                         DVM                3842   1     3     
DVM          :DVM:SOURce?                                        DVM                3842   -1    4     
DVM          :DVM:MODE                                           DVM                3843   1     5     
DVM          :DVM:MODE?                                          DVM                3843   -1    6     
HISTogram    :HISTogram:DISPlay                                  histo              17153  -1    0     
HISTogram    :HISTogram:DISPlay?                                 histo              17153  -1    1     
HISTogram    :HISTogram:TYPE                                     histo              17154  -1    2     
HISTogram    :HISTogram:TYPE?                                    histo              17154  -1    3     
HISTogram    :HISTogram:SOURce                                   histo              17155  -1    4     
HISTogram    :HISTogram:SOURce?                                  histo              17155  -1    5     
HISTogram    :HISTogram:SIZE                                     histo              17157  -1    6     
HISTogram    :HISTogram:SIZE?                                    histo              17157  -1    7     
HISTogram    :HISTogram:STATic                                   histo              17158  -1    0     
HISTogram    :HISTogram:STATic?                                  histo              17158  -1    1     
HISTogram    :HISTogram:RESet                                    histo              17159  -1    1     
HISTogram    :HISTogram:BLIMit                                   histo              14     -1    8     
HISTogram    :HISTogram:BLIMit?                                  histo              14     -1    9     
HISTogram    :HISTogram:LLIMit                                   histo              16     -1    10    
HISTogram    :HISTogram:LLIMit?                                  histo              16     -1    11    
HISTogram    :HISTogram:RLIMit                                   histo              15     -1    10    
HISTogram    :HISTogram:RLIMit?                                  histo              15     -1    11    
HISTogram    :HISTogram:TLIMit                                   histo              13     -1    8     
HISTogram    :HISTogram:TLIMit?                                  histo              13     -1    9     
JITTer       :JITTer:SOURce                                      EyeJit             4865   -1    0     
JITTer       :JITTer:SOURce?                                     EyeJit             4865   -1    1     
JITTer       :JITTer:HISTogram:APPLy                             EyeJit             4903   -1    2     
JITTer       :JITTer:HISTogram:APPLy?                            EyeJit             4903   -1    3     
JITTer       :JITTer:SPECtrum:APPLy                              EyeJit             4889   -1    2     
JITTer       :JITTer:SPECtrum:APPLy?                             EyeJit             4889   -1    3     
JITTer       :JITTer:TRENd:APPLy                                 EyeJit             4888   -1    2     
JITTer       :JITTer:TRENd:APPLy?                                EyeJit             4888   -1    3     
LA           :LA:STATe                                           la                 32     -1    0     
LA           :LA:STATe?                                          la                 32     -1    1     
LA           :LA:ACTive                                          la                 11009  -1    2     
LA           :LA:ACTive?                                         la                 11009  -1    3     
LA           :LA:DISPlay                                         la                 23     -1    0     
LA           :LA:DISPlay?                                        la                 23     -1    4     
LA           :LA:AUTosort                                        la                 11014  -1    5     
LA           :LA:DELete                                          la                 30     -1    6     
LA           :LA:SIZE                                            la                 11015  -1    7     
LA           :LA:SIZE?                                           la                 11015  -1    8     
LA           :LA:TCALibrate                                      la                 11031  -1    9      s 
LA           :LA:TCALibrate?                                     la                 11031  -1    10     s 
LA           :LA:DIGital:DISPlay                                 la                 24     -1    0      s 
LA           :LA:DIGital:DISPlay?                                la                 24     -1    11     s 
LA           :LA:DIGital:POSition                                la                 25     -1    12     s 
LA           :LA:DIGital:POSition?                               la                 25     -1    11     s 
LA           :LA:DIGital:LABel                                   la                 26     -1    14     s 
LA           :LA:DIGital:LABel?                                  la                 26     -1    11     s 
LA           :LA:POD1:DISPlay                                    la                 11020  -1    0      s 
LA           :LA:POD1:DISPlay?                                   la                 11020  -1    1      s 
LA           :LA:POD1:THReshold                                  la                 29     -1    16     V 
LA           :LA:POD1:THReshold?                                 la                 29     -1    17     V 
LA           :LA:POD2:DISPlay                                    la                 11021  -1    0      V 
LA           :LA:POD2:DISPlay?                                   la                 11021  -1    1      V 
LA           :LA:POD2:THReshold                                  la                 28     -1    16     V 
LA           :LA:POD2:THReshold?                                 la                 28     -1    17     V 
LA           :LA:GROup:APPend                                    la                 27     2     11     V 
LA           :LA:probe:status?                                   la                 31     -1    1      V 
LAN          :LAN:DHCP                                           ioset              1      -1    0     
LAN          :LAN:DHCP?                                          ioset              1      -1    1     
LAN          :LAN:AUToip                                         ioset              2      -1    0     
LAN          :LAN:AUToip?                                        ioset              2      -1    1     
LAN          :LAN:GATeway                                        ioset              9      -1    2     
LAN          :LAN:GATeway?                                       ioset              9      -1    3     
LAN          :LAN:DNS                                            ioset              10     -1    2     
LAN          :LAN:DNS?                                           ioset              10     -1    3     
LAN          :LAN:MAC?                                           ioset              11     -1    3     
LAN          :LAN:DSERver?                                       ioset              15     -1    3     
LAN          :LAN:MANual                                         ioset              3      -1    0     
LAN          :LAN:MANual?                                        ioset              3      -1    1     
LAN          :LAN:INITiate                                       ioset              17     -1    1     
LAN          :LAN:IPADdress                                      ioset              7      -1    2     
LAN          :LAN:IPADdress?                                     ioset              7      -1    3     
LAN          :LAN:SMASk                                          ioset              8      -1    2     
LAN          :LAN:SMASk?                                         ioset              8      -1    3     
LAN          :LAN:STATus?                                        ioset              6      -1    4     
LAN          :LAN:VISA?                                          ioset              13     0     5     
LAN          :LAN:MDNS                                           ioset              12556  -1    0     
LAN          :LAN:MDNS?                                          ioset              12556  -1    1     
LAN          :LAN:APPLy                                          ioset              12550  -1    1     
LAN          :LAN:HOST:NAME                                      ioset              12557  -1    2     
LAN          :LAN:HOST:NAME?                                     ioset              12557  -1    3     
LAN          :LAN:DOMain                                         ioset              18     -1    2     
LAN          :LAN:DOMain?                                        ioset              18     -1    3     
LAN          :LAN:DESCription                                    ioset              19     -1    2     
LAN          :LAN:DESCription?                                   ioset              19     -1    3     
LAN          :LAN:IPMode                                         ioset              12549  -1    6     
LAN          :LAN:WEBControl:DEFault                             ioset              20     -1    6     
MASK         :MASK:ENABle                                        mask               5889   1     0     
MASK         :MASK:ENABle?                                       mask               5889   -1    1     
MASK         :MASK:SOURce                                        mask               5890   -1    2     
MASK         :MASK:SOURce?                                       mask               5890   -1    3     
MASK         :MASK:OPERate                                       mask               5891   -1    4     
MASK         :MASK:OPERate?                                      mask               5891   -1    5     
MASK         :MASK:MDISplay                                      mask               5902   -1    0     
MASK         :MASK:MDISplay?                                     mask               5902   -1    1     
MASK         :MASK:X                                             mask               13     -1    6     
MASK         :MASK:X?                                            mask               13     -1    7     
MASK         :MASK:Y                                             mask               14     -1    6     
MASK         :MASK:Y?                                            mask               14     -1    7     
MASK         :MASK:CREate                                        mask               5897   -1    7     
MASK         :MASK:RESet                                         mask               12     -1    7     
MASK         :MASK:NUMBers?                                      mask               17     -1    9     
MASK         :MASK:ERRaction                                     mask               5901   -1    10    
MASK         :MASK:ERRaction?                                    mask               5901   -1    9     
MATH1        :MATH1:DISPlay                                      math1              6401   -1    0     
MATH1        :MATH1:DISPlay?                                     math1              6401   -1    1     
MATH1        :MATH1:OPERator                                     math1              6402   -1    2     
MATH1        :MATH1:OPERator?                                    math1              6402   -1    3     
MATH1        :MATH1:SOURce1                                      math1              6404   -1    4     
MATH1        :MATH1:SOURce1?                                     math1              6404   -1    5     
MATH1        :MATH1:SOURce2                                      math1              6405   -1    4     
MATH1        :MATH1:SOURce2?                                     math1              6405   -1    5     
MATH1        :MATH1:LSOurce1                                     math1              6424   -1    6     
MATH1        :MATH1:LSOurce1?                                    math1              6424   -1    7     
MATH1        :MATH1:LSOurce2                                     math1              6425   -1    6     
MATH1        :MATH1:LSOurce2?                                    math1              6425   -1    7     
MATH1        :MATH1:SCALe                                        math1              6431   -1    8     
MATH1        :MATH1:SCALe?                                       math1              6431   -1    9     
MATH1        :MATH1:OFFSet                                       math1              6449   -1    8     
MATH1        :MATH1:OFFSet?                                      math1              6449   -1    9     
MATH1        :MATH1:INVert                                       math1              6403   -1    0     
MATH1        :MATH1:INVert?                                      math1              6403   -1    1     
MATH1        :MATH1:RESet                                        math1              6440   -1    1     
MATH1        :MATH1:FFT:SOURce                                   math1              6406   -1    10    
MATH1        :MATH1:FFT:SOURce?                                  math1              6406   -1    11    
MATH1        :MATH1:FFT:WINDow                                   math1              6412   -1    12    
MATH1        :MATH1:FFT:WINDow?                                  math1              6412   -1    13    
MATH1        :MATH1:FFT:SPLit                                    math1              51     -1    0     
MATH1        :MATH1:FFT:SPLit?                                   math1              51     -1    1     
MATH1        :MATH1:FFT:UNIT                                     math1              6414   -1    14    
MATH1        :MATH1:FFT:UNIT?                                    math1              6414   -1    15    
MATH1        :MATH1:FFT:SCALe                                    math1              6411   -1    8     
MATH1        :MATH1:FFT:SCALe?                                   math1              6411   -1    9     
MATH1        :MATH1:FFT:OFFSet                                   math1              6450   -1    8     
MATH1        :MATH1:FFT:OFFSet?                                  math1              6450   -1    9     
MATH1        :MATH1:FFT:HSCale                                   math1              6408   -1    16     Hz 
MATH1        :MATH1:FFT:HSCale?                                  math1              6408   -1    17     33 
MATH1        :MATH1:FFT:HCENter                                  math1              6407   -1    16     Hz 
MATH1        :MATH1:FFT:HCENter?                                 math1              6407   -1    17     Hz 
MATH1        :MATH1:FFT:FREQuency:STARt                          math1              6409   -1    16     Hz 
MATH1        :MATH1:FFT:FREQuency:STARt?                         math1              6409   -1    17     Hz 
MATH1        :MATH1:FFT:FREQuency:END                            math1              6410   -1    16     Hz 
MATH1        :MATH1:FFT:FREQuency:END?                           math1              6410   -1    17     Hz 
MATH1        :MATH1:FFT:SEARch:ENABle                            math1              6418   -1    0      Hz 
MATH1        :MATH1:FFT:SEARch:ENABle?                           math1              6418   -1    1      Hz 
MATH1        :MATH1:FFT:SEARch:NUM                               math1              6419   -1    18     Hz 
MATH1        :MATH1:FFT:SEARch:NUM?                              math1              6419   -1    19     Hz 
MATH1        :MATH1:FFT:SEARch:THReshold                         math1              6420   -1    8      Hz 
MATH1        :MATH1:FFT:SEARch:THReshold?                        math1              6420   -1    9      Hz 
MATH1        :MATH1:FFT:SEARch:EXCursion                         math1              6421   -1    8      Hz 
MATH1        :MATH1:FFT:SEARch:EXCursion?                        math1              6421   -1    9      Hz 
MATH1        :MATH1:FFT:SEARch:ORDer                             math1              6422   -1    20     Hz 
MATH1        :MATH1:FFT:SEARch:ORDer?                            math1              6422   -1    21     Hz 
MATH1        :MATH1:FFT:SEARch:Res?                              math1              52     -1    22     Hz 
MATH1        :MATH1:FILTer:TYPE                                  math1              6402   -1    23     Hz 
MATH1        :MATH1:FILTer:TYPE?                                 math1              6402   -1    24     Hz 
MATH1        :MATH1:FILTer:W1                                    math1              49     -1    16     Hz 
MATH1        :MATH1:FILTer:W1?                                   math1              49     -1    17     Hz 
MATH1        :MATH1:FILTer:W2                                    math1              50     -1    16     Hz 
MATH1        :MATH1:FILTer:W2?                                   math1              50     -1    17     Hz 
MATH1        :MATH1:SENSitivity                                  math1              6430   -1    25     div 
MATH1        :MATH1:SENSitivity?                                 math1              6430   -1    26     div 
MATH1        :MATH1:DISTance                                     math1              6432   -1    18     div 
MATH1        :MATH1:DISTance?                                    math1              6432   -1    19     div 
MATH1        :MATH1:THReshold1                                   math1              6426   -1    16     V 
MATH1        :MATH1:THReshold1?                                  math1              6426   -1    17     V 
MATH1        :MATH1:THReshold2                                   math1              6427   -1    16     V 
MATH1        :MATH1:THReshold2?                                  math1              6427   -1    17     V 
MATH1        :MATH1:THReshold3                                   math1              6428   -1    16     V 
MATH1        :MATH1:THReshold3?                                  math1              6428   -1    17     V 
MATH1        :MATH1:THReshold4                                   math1              6429   -1    16     V 
MATH1        :MATH1:THReshold4?                                  math1              6429   -1    17     V 
MATH2        :MATH2:DISPlay                                      math2              6401   -1    0     
MATH2        :MATH2:DISPlay?                                     math2              6401   -1    1     
MATH2        :MATH2:OPERator                                     math2              6402   -1    2     
MATH2        :MATH2:OPERator?                                    math2              6402   -1    3     
MATH2        :MATH2:SOURce1                                      math2              6404   -1    4     
MATH2        :MATH2:SOURce1?                                     math2              6404   -1    5     
MATH2        :MATH2:SOURce2                                      math2              6405   -1    4     
MATH2        :MATH2:SOURce2?                                     math2              6405   -1    5     
MATH2        :MATH2:LSOurce1                                     math2              6424   -1    6     
MATH2        :MATH2:LSOurce1?                                    math2              6424   -1    7     
MATH2        :MATH2:LSOurce2                                     math2              6425   -1    6     
MATH2        :MATH2:LSOurce2?                                    math2              6425   -1    7     
MATH2        :MATH2:SCALe                                        math2              6431   -1    8     
MATH2        :MATH2:SCALe?                                       math2              6431   -1    9     
MATH2        :MATH2:OFFSet                                       math2              6449   -1    8     
MATH2        :MATH2:OFFSet?                                      math2              6449   -1    9     
MATH2        :MATH2:INVert                                       math2              6403   -1    0     
MATH2        :MATH2:INVert?                                      math2              6403   -1    1     
MATH2        :MATH2:RESet                                        math2              6440   -1    1     
MATH2        :MATH2:FFT:SOURce                                   math2              6406   -1    10    
MATH2        :MATH2:FFT:SOURce?                                  math2              6406   -1    11    
MATH2        :MATH2:FFT:WINDow                                   math2              6412   -1    12    
MATH2        :MATH2:FFT:WINDow?                                  math2              6412   -1    13    
MATH2        :MATH2:FFT:SPLit                                    math2              51     -1    0     
MATH2        :MATH2:FFT:SPLit?                                   math2              51     -1    1     
MATH2        :MATH2:FFT:UNIT                                     math2              6414   -1    14    
MATH2        :MATH2:FFT:UNIT?                                    math2              6414   -1    15    
MATH2        :MATH2:FFT:SCALe                                    math2              6411   -1    8     
MATH2        :MATH2:FFT:SCALe?                                   math2              6411   -1    9     
MATH2        :MATH2:FFT:OFFSet                                   math2              6450   -1    8     
MATH2        :MATH2:FFT:OFFSet?                                  math2              6450   -1    9     
MATH2        :MATH2:FFT:HSCale                                   math2              6408   -1    16     Hz 
MATH2        :MATH2:FFT:HSCale?                                  math2              6408   -1    17     33 
MATH2        :MATH2:FFT:HCENter                                  math2              6407   -1    16     Hz 
MATH2        :MATH2:FFT:HCENter?                                 math2              6407   -1    17     Hz 
MATH2        :MATH2:FFT:FREQuency:STARt                          math2              6409   -1    16     Hz 
MATH2        :MATH2:FFT:FREQuency:STARt?                         math2              6409   -1    17     Hz 
MATH2        :MATH2:FFT:FREQuency:END                            math2              6410   -1    16     Hz 
MATH2        :MATH2:FFT:FREQuency:END?                           math2              6410   -1    17     Hz 
MATH2        :MATH2:FFT:SEARch:ENABle                            math2              6418   -1    0      Hz 
MATH2        :MATH2:FFT:SEARch:ENABle?                           math2              6418   -1    1      Hz 
MATH2        :MATH2:FFT:SEARch:NUM                               math2              6419   -1    18     Hz 
MATH2        :MATH2:FFT:SEARch:NUM?                              math2              6419   -1    19     Hz 
MATH2        :MATH2:FFT:SEARch:THReshold                         math2              6420   -1    8      Hz 
MATH2        :MATH2:FFT:SEARch:THReshold?                        math2              6420   -1    9      Hz 
MATH2        :MATH2:FFT:SEARch:EXCursion                         math2              6421   -1    8      Hz 
MATH2        :MATH2:FFT:SEARch:EXCursion?                        math2              6421   -1    9      Hz 
MATH2        :MATH2:FFT:SEARch:ORDer                             math2              6422   -1    20     Hz 
MATH2        :MATH2:FFT:SEARch:ORDer?                            math2              6422   -1    21     Hz 
MATH2        :MATH2:FFT:SEARch:Res?                              math2              52     -1    22     Hz 
MATH2        :MATH2:FILTer:TYPE                                  math2              6402   -1    23     Hz 
MATH2        :MATH2:FILTer:TYPE?                                 math2              6402   -1    24     Hz 
MATH2        :MATH2:FILTer:W1                                    math2              49     -1    16     Hz 
MATH2        :MATH2:FILTer:W1?                                   math2              49     -1    17     Hz 
MATH2        :MATH2:FILTer:W2                                    math2              50     -1    16     Hz 
MATH2        :MATH2:FILTer:W2?                                   math2              50     -1    17     Hz 
MATH2        :MATH2:SENSitivity                                  math2              6430   -1    25     div 
MATH2        :MATH2:SENSitivity?                                 math2              6430   -1    26     div 
MATH2        :MATH2:DISTance                                     math2              6432   -1    18     div 
MATH2        :MATH2:DISTance?                                    math2              6432   -1    19     div 
MATH2        :MATH2:THReshold1                                   math2              6426   -1    16     V 
MATH2        :MATH2:THReshold1?                                  math2              6426   -1    17     V 
MATH2        :MATH2:THReshold2                                   math2              6427   -1    16     V 
MATH2        :MATH2:THReshold2?                                  math2              6427   -1    17     V 
MATH2        :MATH2:THReshold3                                   math2              6428   -1    16     V 
MATH2        :MATH2:THReshold3?                                  math2              6428   -1    17     V 
MATH2        :MATH2:THReshold4                                   math2              6429   -1    16     V 
MATH2        :MATH2:THReshold4?                                  math2              6429   -1    17     V 
MATH3        :MATH3:DISPlay                                      math3              6401   -1    0     
MATH3        :MATH3:DISPlay?                                     math3              6401   -1    1     
MATH3        :MATH3:OPERator                                     math3              6402   -1    2     
MATH3        :MATH3:OPERator?                                    math3              6402   -1    3     
MATH3        :MATH3:SOURce1                                      math3              6404   -1    4     
MATH3        :MATH3:SOURce1?                                     math3              6404   -1    5     
MATH3        :MATH3:SOURce2                                      math3              6405   -1    4     
MATH3        :MATH3:SOURce2?                                     math3              6405   -1    5     
MATH3        :MATH3:LSOurce1                                     math3              6424   -1    6     
MATH3        :MATH3:LSOurce1?                                    math3              6424   -1    7     
MATH3        :MATH3:LSOurce2                                     math3              6425   -1    6     
MATH3        :MATH3:LSOurce2?                                    math3              6425   -1    7     
MATH3        :MATH3:SCALe                                        math3              6431   -1    8     
MATH3        :MATH3:SCALe?                                       math3              6431   -1    9     
MATH3        :MATH3:OFFSet                                       math3              6449   -1    8     
MATH3        :MATH3:OFFSet?                                      math3              6449   -1    9     
MATH3        :MATH3:INVert                                       math3              6403   -1    0     
MATH3        :MATH3:INVert?                                      math3              6403   -1    1     
MATH3        :MATH3:RESet                                        math3              6440   -1    1     
MATH3        :MATH3:FFT:SOURce                                   math3              6406   -1    10    
MATH3        :MATH3:FFT:SOURce?                                  math3              6406   -1    11    
MATH3        :MATH3:FFT:WINDow                                   math3              6412   -1    12    
MATH3        :MATH3:FFT:WINDow?                                  math3              6412   -1    13    
MATH3        :MATH3:FFT:SPLit                                    math3              51     -1    0     
MATH3        :MATH3:FFT:SPLit?                                   math3              51     -1    1     
MATH3        :MATH3:FFT:UNIT                                     math3              6414   -1    14    
MATH3        :MATH3:FFT:UNIT?                                    math3              6414   -1    15    
MATH3        :MATH3:FFT:SCALe                                    math3              6411   -1    8     
MATH3        :MATH3:FFT:SCALe?                                   math3              6411   -1    9     
MATH3        :MATH3:FFT:OFFSet                                   math3              6450   -1    8     
MATH3        :MATH3:FFT:OFFSet?                                  math3              6450   -1    9     
MATH3        :MATH3:FFT:HSCale                                   math3              6408   -1    16     Hz 
MATH3        :MATH3:FFT:HSCale?                                  math3              6408   -1    17     33 
MATH3        :MATH3:FFT:HCENter                                  math3              6407   -1    16     Hz 
MATH3        :MATH3:FFT:HCENter?                                 math3              6407   -1    17     Hz 
MATH3        :MATH3:FFT:FREQuency:STARt                          math3              6409   -1    16     Hz 
MATH3        :MATH3:FFT:FREQuency:STARt?                         math3              6409   -1    17     Hz 
MATH3        :MATH3:FFT:FREQuency:END                            math3              6410   -1    16     Hz 
MATH3        :MATH3:FFT:FREQuency:END?                           math3              6410   -1    17     Hz 
MATH3        :MATH3:FFT:SEARch:ENABle                            math3              6418   -1    0      Hz 
MATH3        :MATH3:FFT:SEARch:ENABle?                           math3              6418   -1    1      Hz 
MATH3        :MATH3:FFT:SEARch:NUM                               math3              6419   -1    18     Hz 
MATH3        :MATH3:FFT:SEARch:NUM?                              math3              6419   -1    19     Hz 
MATH3        :MATH3:FFT:SEARch:THReshold                         math3              6420   -1    8      Hz 
MATH3        :MATH3:FFT:SEARch:THReshold?                        math3              6420   -1    9      Hz 
MATH3        :MATH3:FFT:SEARch:EXCursion                         math3              6421   -1    8      Hz 
MATH3        :MATH3:FFT:SEARch:EXCursion?                        math3              6421   -1    9      Hz 
MATH3        :MATH3:FFT:SEARch:ORDer                             math3              6422   -1    20     Hz 
MATH3        :MATH3:FFT:SEARch:ORDer?                            math3              6422   -1    21     Hz 
MATH3        :MATH3:FFT:SEARch:Res?                              math3              52     -1    22     Hz 
MATH3        :MATH3:FILTer:TYPE                                  math3              6402   -1    23     Hz 
MATH3        :MATH3:FILTer:TYPE?                                 math3              6402   -1    24     Hz 
MATH3        :MATH3:FILTer:W1                                    math3              49     -1    16     Hz 
MATH3        :MATH3:FILTer:W1?                                   math3              49     -1    17     Hz 
MATH3        :MATH3:FILTer:W2                                    math3              50     -1    16     Hz 
MATH3        :MATH3:FILTer:W2?                                   math3              50     -1    17     Hz 
MATH3        :MATH3:SENSitivity                                  math3              6430   -1    25     div 
MATH3        :MATH3:SENSitivity?                                 math3              6430   -1    26     div 
MATH3        :MATH3:DISTance                                     math3              6432   -1    18     div 
MATH3        :MATH3:DISTance?                                    math3              6432   -1    19     div 
MATH3        :MATH3:THReshold1                                   math3              6426   -1    16     V 
MATH3        :MATH3:THReshold1?                                  math3              6426   -1    17     V 
MATH3        :MATH3:THReshold2                                   math3              6427   -1    16     V 
MATH3        :MATH3:THReshold2?                                  math3              6427   -1    17     V 
MATH3        :MATH3:THReshold3                                   math3              6428   -1    16     V 
MATH3        :MATH3:THReshold3?                                  math3              6428   -1    17     V 
MATH3        :MATH3:THReshold4                                   math3              6429   -1    16     V 
MATH3        :MATH3:THReshold4?                                  math3              6429   -1    17     V 
MATH4        :MATH4:DISPlay                                      math4              6401   -1    0     
MATH4        :MATH4:DISPlay?                                     math4              6401   -1    1     
MATH4        :MATH4:OPERator                                     math4              6402   -1    2     
MATH4        :MATH4:OPERator?                                    math4              6402   -1    3     
MATH4        :MATH4:SOURce1                                      math4              6404   -1    4     
MATH4        :MATH4:SOURce1?                                     math4              6404   -1    5     
MATH4        :MATH4:SOURce2                                      math4              6405   -1    4     
MATH4        :MATH4:SOURce2?                                     math4              6405   -1    5     
MATH4        :MATH4:LSOurce1                                     math4              6424   -1    6     
MATH4        :MATH4:LSOurce1?                                    math4              6424   -1    7     
MATH4        :MATH4:LSOurce2                                     math4              6425   -1    6     
MATH4        :MATH4:LSOurce2?                                    math4              6425   -1    7     
MATH4        :MATH4:SCALe                                        math4              6431   -1    8     
MATH4        :MATH4:SCALe?                                       math4              6431   -1    9     
MATH4        :MATH4:OFFSet                                       math4              6449   -1    8     
MATH4        :MATH4:OFFSet?                                      math4              6449   -1    9     
MATH4        :MATH4:INVert                                       math4              6403   -1    0     
MATH4        :MATH4:INVert?                                      math4              6403   -1    1     
MATH4        :MATH4:RESet                                        math4              6440   -1    1     
MATH4        :MATH4:FFT:SOURce                                   math4              6406   -1    10    
MATH4        :MATH4:FFT:SOURce?                                  math4              6406   -1    11    
MATH4        :MATH4:FFT:WINDow                                   math4              6412   -1    12    
MATH4        :MATH4:FFT:WINDow?                                  math4              6412   -1    13    
MATH4        :MATH4:FFT:SPLit                                    math4              51     -1    0     
MATH4        :MATH4:FFT:SPLit?                                   math4              51     -1    1     
MATH4        :MATH4:FFT:UNIT                                     math4              6414   -1    14    
MATH4        :MATH4:FFT:UNIT?                                    math4              6414   -1    15    
MATH4        :MATH4:FFT:SCALe                                    math4              6411   -1    8     
MATH4        :MATH4:FFT:SCALe?                                   math4              6411   -1    9     
MATH4        :MATH4:FFT:OFFSet                                   math4              6450   -1    8     
MATH4        :MATH4:FFT:OFFSet?                                  math4              6450   -1    9     
MATH4        :MATH4:FFT:HSCale                                   math4              6408   -1    16     Hz 
MATH4        :MATH4:FFT:HSCale?                                  math4              6408   -1    17     33 
MATH4        :MATH4:FFT:HCENter                                  math4              6407   -1    16     Hz 
MATH4        :MATH4:FFT:HCENter?                                 math4              6407   -1    17     Hz 
MATH4        :MATH4:FFT:FREQuency:STARt                          math4              6409   -1    16     Hz 
MATH4        :MATH4:FFT:FREQuency:STARt?                         math4              6409   -1    17     Hz 
MATH4        :MATH4:FFT:FREQuency:END                            math4              6410   -1    16     Hz 
MATH4        :MATH4:FFT:FREQuency:END?                           math4              6410   -1    17     Hz 
MATH4        :MATH4:FFT:SEARch:ENABle                            math4              6418   -1    0      Hz 
MATH4        :MATH4:FFT:SEARch:ENABle?                           math4              6418   -1    1      Hz 
MATH4        :MATH4:FFT:SEARch:NUM                               math4              6419   -1    18     Hz 
MATH4        :MATH4:FFT:SEARch:NUM?                              math4              6419   -1    19     Hz 
MATH4        :MATH4:FFT:SEARch:THReshold                         math4              6420   -1    8      Hz 
MATH4        :MATH4:FFT:SEARch:THReshold?                        math4              6420   -1    9      Hz 
MATH4        :MATH4:FFT:SEARch:EXCursion                         math4              6421   -1    8      Hz 
MATH4        :MATH4:FFT:SEARch:EXCursion?                        math4              6421   -1    9      Hz 
MATH4        :MATH4:FFT:SEARch:ORDer                             math4              6422   -1    20     Hz 
MATH4        :MATH4:FFT:SEARch:ORDer?                            math4              6422   -1    21     Hz 
MATH4        :MATH4:FFT:SEARch:Res?                              math4              52     -1    22     Hz 
MATH4        :MATH4:FILTer:TYPE                                  math4              6402   -1    23     Hz 
MATH4        :MATH4:FILTer:TYPE?                                 math4              6402   -1    24     Hz 
MATH4        :MATH4:FILTer:W1                                    math4              49     -1    16     Hz 
MATH4        :MATH4:FILTer:W1?                                   math4              49     -1    17     Hz 
MATH4        :MATH4:FILTer:W2                                    math4              50     -1    16     Hz 
MATH4        :MATH4:FILTer:W2?                                   math4              50     -1    17     Hz 
MATH4        :MATH4:SENSitivity                                  math4              6430   -1    25     div 
MATH4        :MATH4:SENSitivity?                                 math4              6430   -1    26     div 
MATH4        :MATH4:DISTance                                     math4              6432   -1    18     div 
MATH4        :MATH4:DISTance?                                    math4              6432   -1    19     div 
MATH4        :MATH4:THReshold1                                   math4              6426   -1    16     V 
MATH4        :MATH4:THReshold1?                                  math4              6426   -1    17     V 
MATH4        :MATH4:THReshold2                                   math4              6427   -1    16     V 
MATH4        :MATH4:THReshold2?                                  math4              6427   -1    17     V 
MATH4        :MATH4:THReshold3                                   math4              6428   -1    16     V 
MATH4        :MATH4:THReshold3?                                  math4              6428   -1    17     V 
MATH4        :MATH4:THReshold4                                   math4              6429   -1    16     V 
MATH4        :MATH4:THReshold4?                                  math4              6429   -1    17     V 
MEASure      :MEASure:SOURce                                     measure            2820   -1    0     
MEASure      :MEASure:SOURce?                                    measure            2820   -1    1     
MEASure      :MEASure:COUNter:ENABle                             counter            3329   -1    2     
MEASure      :MEASure:COUNter:ENABle?                            counter            3329   -1    3     
MEASure      :MEASure:COUNter:SOURce                             counter            3330   -1    4     
MEASure      :MEASure:COUNter:SOURce?                            counter            3330   -1    5     
MEASure      :MEASure:COUNter:VALue?                             counter            3      -1    6      Hz 
MEASure      :MEASure:CLEar                                      measure            22     1     7      Hz 
MEASure      :MEASure:AMSource                                   measure            2830   1     8      Hz 
MEASure      :MEASure:AMSource?                                  measure            2830   -1    9      Hz 
MEASure      :MEASure:STATistic:DISPlay                          measure            2852   -1    2      Hz 
MEASure      :MEASure:STATistic:DISPlay?                         measure            2852   -1    3      Hz 
MEASure      :MEASure:STATistic:RESet                            measure            2854   -1    3      Hz 
MEASure      :MEASure:STATistic:ITEM                             measure            15     1     0      Hz 
MEASure      :MEASure:STATistic:ITEM?                            measure            16     2     0      Hz 
MEASure      :MEASure:SETup:MAX                                  measure            2835   -1    13     Hz 
MEASure      :MEASure:SETup:MAX?                                 measure            2835   -1    14     Hz 
MEASure      :MEASure:SETup:MID                                  measure            2837   -1    13     Hz 
MEASure      :MEASure:SETup:MID?                                 measure            2837   -1    14     Hz 
MEASure      :MEASure:SETup:MIN                                  measure            2839   -1    13     Hz 
MEASure      :MEASure:SETup:MIN?                                 measure            2839   -1    14     Hz 
MEASure      :MEASure:SETup:PSA                                  measure            2820   -1    0      Hz 
MEASure      :MEASure:SETup:PSA?                                 measure            2820   -1    1      Hz 
MEASure      :MEASure:SETup:PSB                                  measure            2821   -1    0      Hz 
MEASure      :MEASure:SETup:PSB?                                 measure            2821   -1    1      Hz 
MEASure      :MEASure:SETup:DSA                                  measure            2820   -1    0      Hz 
MEASure      :MEASure:SETup:DSA?                                 measure            2820   -1    1      Hz 
MEASure      :MEASure:SETup:DSB                                  measure            2821   -1    0      Hz 
MEASure      :MEASure:SETup:DSB?                                 measure            2821   -1    1      Hz 
MEASure      :MEASure:THReshold:SOURce                           measure            2833   -1    15     Hz 
MEASure      :MEASure:THReshold:DEFault                          measure            2840   -1    15     Hz 
MEASure      :MEASure:MODE                                       measure            2844   -1    16     Hz 
MEASure      :MEASure:MODE?                                      measure            2844   -1    17     Hz 
MEASure      :MEASure:AREA                                       measure            2845   -1    18     Hz 
MEASure      :MEASure:AREA?                                      measure            2845   -1    19     Hz 
MEASure      :MEASure:TYPE                                       measure            2832   -1    20     Hz 
MEASure      :MEASure:TYPE?                                      measure            2832   -1    21     Hz 
MEASure      :MEASure:CREGion:CAX                                measure            2846   -1    22     Hz 
MEASure      :MEASure:CREGion:CAX?                               measure            2846   -1    14     Hz 
MEASure      :MEASure:CREGion:CBX                                measure            2847   -1    22     Hz 
MEASure      :MEASure:CREGion:CBX?                               measure            2847   -1    14     Hz 
MEASure      :MEASure:ITEM                                       measure            13     1     0      Hz 
MEASure      :MEASure:ITEM?                                      measure            14     1     0      Hz 
MEASure      :MEASure:EPOS:SA?                                   measure            17     -1    0      Hz 
MEASure      :MEASure:EPOS:SB?                                   measure            18     -1    0      Hz 
MEASure      :MEASure:CATegory                                   measure            2822   -1    22     Hz 
MEASure      :MEASure:CATegory?                                  measure            2822   -1    14     Hz 
POWer        :POWer:TYPE                                         UPA.powerQuality   4353   -1    0     
POWer        :POWer:TYPE?                                        UPA.powerQuality   2      -1    1     
POWer        :POWer:CURRentsource                                UPA.powerQuality   4356   -1    2     
POWer        :POWer:CURRentsource?                               UPA.powerQuality   4356   -1    3     
POWer        :POWer:VOLTagesource                                UPA.powerQuality   4355   -1    2     
POWer        :POWer:VOLTagesource?                               UPA.powerQuality   4355   -1    3     
POWer        :POWer:REFLevel:METHod                              UPA.powerQuality   4358   -1    4     
POWer        :POWer:REFLevel:METHod?                             UPA.powerQuality   4358   -1    5     
POWer        :POWer:REFLevel:ABSolute:HIGH                       UPA.powerQuality   4362   -1    6     
POWer        :POWer:REFLevel:ABSolute:HIGH?                      UPA.powerQuality   4362   -1    7     
POWer        :POWer:REFLevel:ABSolute:LOW                        UPA.powerQuality   4364   -1    6     
POWer        :POWer:REFLevel:ABSolute:LOW?                       UPA.powerQuality   4364   -1    7     
POWer        :POWer:REFLevel:ABSolute:MID                        UPA.powerQuality   4363   -1    6     
POWer        :POWer:REFLevel:ABSolute:MID?                       UPA.powerQuality   4363   -1    7     
POWer        :POWer:REFLevel:PERCent:HIGH                        UPA.powerQuality   4359   -1    8     
POWer        :POWer:REFLevel:PERCent:HIGH?                       UPA.powerQuality   4359   -1    9     
POWer        :POWer:REFLevel:PERCent:LOW                         UPA.powerQuality   4361   -1    8     
POWer        :POWer:REFLevel:PERCent:LOW?                        UPA.powerQuality   4361   -1    9     
POWer        :POWer:REFLevel:PERCent:MID                         UPA.powerQuality   4360   -1    8     
POWer        :POWer:REFLevel:PERCent:MID?                        UPA.powerQuality   4360   -1    9     
POWer        :POWer:QUALity:DISPlay                              UPA.powerQuality   4369   -1    10    
POWer        :POWer:QUALity:DISPlay?                             UPA.powerQuality   4369   -1    11    
POWer        :POWer:QUALity:FREQreference                        UPA.powerQuality   4370   -1    12    
POWer        :POWer:QUALity:FREQreference?                       UPA.powerQuality   4370   -1    13    
POWer        :POWer:RIPPle:SOURce                                UPA.ripple         4374   -1    2     
POWer        :POWer:RIPPle:SOURce?                               UPA.ripple         4374   -1    3     
POWer        :POWer:RIPPle:DISPlay                               UPA.ripple         4376   -1    10    
POWer        :POWer:RIPPle:DISPlay?                              UPA.ripple         4376   -1    11    
POWer        :POWer:STATistics:RESet                             UPA.ripple         4368   -1    11    
QUICk        :QUICk:OPERation                                    quick              15105  -1    0     
QUICk        :QUICk:OPERation?                                   quick              15105  -1    1     
RECord       :RECord:ENABle                                      record             10497  -1    0     
RECord       :RECord:ENABle?                                     record             10497  -1    1     
RECord       :RECord:STARt                                       record             10498  -1    0     
RECord       :RECord:STARt?                                      record             10498  -1    1     
RECord       :RECord:PLAY                                        record             10499  -1    0     
RECord       :RECord:PLAY?                                       record             10499  -1    1     
RECord       :RECord:CURRent                                     record             10502  -1    2     
RECord       :RECord:CURRent?                                    record             10502  -1    3     
RECord       :RECord:FRAMes                                      record             10504  -1    2     
RECord       :RECord:FRAMes?                                     record             10504  -1    3     
REF          :REFerence:DISPlay                                  ref                19     -1    0     
REF          :REFerence:DISPlay?                                 ref                65536  -1    1     
REF          :REFerence:SOURce                                   ref                22     -1    3     
REF          :REFerence:SOURce?                                  ref                22     -1    2     
REF          :REFerence:VSCale                                   ref                23     -1    5     
REF          :REFerence:VSCale?                                  ref                23     -1    2     
REF          :REFerence:VOFFset                                  ref                24     -1    5     
REF          :REFerence:VOFFset?                                 ref                24     -1    2     
REF          :REFerence:RESet                                    ref                27     -1    2     
REF          :REFerence:CURRent                                  ref                21     -1    2     
REF          :REFerence:SAVe                                     ref                28     -1    2     
REF          :REFerence:COLor                                    ref                25     -1    7     
REF          :REFerence:COLor?                                   ref                25     -1    2     
REF          :REFerence:LABel:ENABle                             ref                7943   -1    0     
REF          :REFerence:LABel:ENABle?                            ref                7943   -1    1     
REF          :REFerence:LABel:CONTent                            ref                26     -1    9     
REF          :REFerence:LABel:CONTent?                           ref                26     -1    2     
SAVE         :SAVE:CSV                                           storage            77     0     0     
SAVE         :SAVE:CSV:FACTors                                   storage            9494   -1    1     
SAVE         :SAVE:CSV:FACTors?                                  storage            9494   -1    2     
SAVE         :SAVE:CSV:LENGth                                    storage            9491   -1    3     
SAVE         :SAVE:CSV:LENGth?                                   storage            9491   -1    4     
SAVE         :SAVE:FORMat                                        storage            21     -1    5     
SAVE         :SAVE:FORMat?                                       storage            21     -1    6     
SAVE         :SAVE:IMAGe                                         storage            64     0     0     
SAVE         :SAVE:IMAGe:TYPE                                    storage            9485   -1    7     
SAVE         :SAVE:IMAGe:TYPE?                                   storage            9485   -1    8     
SAVE         :SAVE:IMAGe:FACTors                                 storage            9494   -1    1     
SAVE         :SAVE:IMAGe:FACTors?                                storage            9494   -1    2     
SAVE         :SAVE:IMAGe:INVert                                  storage            9486   -1    1     
SAVE         :SAVE:IMAGe:INVert?                                 storage            9486   -1    2     
SAVE         :SAVE:IMAGe:COLor                                   storage            9487   -1    9     
SAVE         :SAVE:IMAGe:COLor?                                  storage            9487   -1    10    
SAVE         :SAVE:SETup                                         storage            66     0     0     
SAVE         :SAVE:WAVeform                                      storage            65     0     0     
SAVE         :SAVE:STATus?                                       storage            30     -1    11    
SAVE         :LOAd:SETup                                         storage            129    -1    0     
SEARch       :SEARch:STATe                                       search             14593  -1    0     
SEARch       :SEARch:STATe?                                      search             14593  -1    1     
SEARch       :SEARch:MODE                                        search             14594  -1    2     
SEARch       :SEARch:MODE?                                       search             14594  -1    3     
SEARch       :SEARch:EVENt                                       search             14     -1    4     
SEARch       :SEARch:EVENt?                                      search             14     -1    5     
SEARch       :SEARch:COUNt?                                      search             15     -1    5     
SEARch       :SEARch:VALue?                                      search             16     -1    4     
SEARch       :SEARch:EDGE:SLOPe                                  search             14626  -1    7     
SEARch       :SEARch:EDGE:SLOPe?                                 search             14626  -1    8     
SEARch       :SEARch:EDGE:SOURce                                 search             14625  -1    9     
SEARch       :SEARch:EDGE:SOURce?                                search             14625  -1    10    
SEARch       :SEARch:EDGE:THReshold                              search             14609  -1    11     V 
SEARch       :SEARch:EDGE:THReshold?                             search             14609  -1    12     V 
SEARch       :SEARch:RUNT:POLarity                               search             14635  -1    13     V 
SEARch       :SEARch:RUNT:POLarity?                              search             14635  -1    14     V 
SEARch       :SEARch:RUNT:QUALifier                              search             14636  -1    15     V 
SEARch       :SEARch:RUNT:QUALifier?                             search             14636  -1    16     V 
SEARch       :SEARch:RUNT:SOURce                                 search             14634  -1    9      V 
SEARch       :SEARch:RUNT:SOURce?                                search             14634  -1    10     V 
SEARch       :SEARch:RUNT:WUPPer                                 search             13     -1    17     V 
SEARch       :SEARch:RUNT:WUPPer?                                search             13     -1    6      V 
SEARch       :SEARch:RUNT:WLOWer                                 search             12     -1    17     V 
SEARch       :SEARch:RUNT:WLOWer?                                search             12     -1    6      V 
SEARch       :SEARch:RUNT:THReshold1                             search             14611  -1    11     V 
SEARch       :SEARch:RUNT:THReshold1?                            search             14611  -1    12     V 
SEARch       :SEARch:RUNT:THReshold2                             search             14612  -1    11     V 
SEARch       :SEARch:RUNT:THReshold2?                            search             14612  -1    12     V 
SEARch       :SEARch:PULSe:POLarity                              search             14629  -1    13     V 
SEARch       :SEARch:PULSe:POLarity?                             search             14629  -1    14     V 
SEARch       :SEARch:PULSe:QUALifier                             search             14630  -1    18     V 
SEARch       :SEARch:PULSe:QUALifier?                            search             14630  -1    19     V 
SEARch       :SEARch:PULSe:SOURce                                search             14628  -1    9      V 
SEARch       :SEARch:PULSe:SOURce?                               search             14628  -1    10     V 
SEARch       :SEARch:PULSe:UWIDth                                search             7      -1    17     V 
SEARch       :SEARch:PULSe:UWIDth?                               search             7      -1    6      V 
SEARch       :SEARch:PULSe:LWIDth                                search             6      -1    17     V 
SEARch       :SEARch:PULSe:LWIDth?                               search             6      -1    6      V 
SEARch       :SEARch:PULSe:THReshold                             search             14609  -1    11     V 
SEARch       :SEARch:PULSe:THReshold?                            search             14609  -1    12     V 
SEARch       :SEARch:SLOPe:POLarity                              search             14641  -1    13     V 
SEARch       :SEARch:SLOPe:POLarity?                             search             14641  -1    14     V 
SEARch       :SEARch:SLOPe:QUALifier                             search             14642  -1    18     V 
SEARch       :SEARch:SLOPe:QUALifier?                            search             14642  -1    19     V 
SEARch       :SEARch:SLOPe:SOURce                                search             14640  -1    9      V 
SEARch       :SEARch:SLOPe:SOURce?                               search             14640  -1    10     V 
SEARch       :SEARch:SLOPe:TUPPer                                search             10     -1    17     V 
SEARch       :SEARch:SLOPe:TUPPer?                               search             10     -1    6      V 
SEARch       :SEARch:SLOPe:TLOWer                                search             9      -1    17     V 
SEARch       :SEARch:SLOPe:TLOWer?                               search             9      -1    6      V 
SEARch       :SEARch:SLOPe:THReshold1                            search             14611  -1    11     V 
SEARch       :SEARch:SLOPe:THReshold1?                           search             14611  -1    12     V 
SEARch       :SEARch:SLOPe:THReshold2                            search             14612  -1    11     V 
SEARch       :SEARch:SLOPe:THReshold2?                           search             14612  -1    12     V 
SOURce       [:SOURce]:FREQuency:FIXed?                          source1            16     -1    0      Hz 
SOURce       [:SOURce]:FREQuency[:FIXed]?                        source1            16     -1    1      Hz 
SOURce       [:SOURce]:PHASe:ADJust?                             source1            19     -1    2      Hz 
SOURce       [:SOURce]:PHASe[:ADJust]?                           source1            19     -1    3      Hz 
SOURce       [:SOURce]:PHASe:INITiate                            source1            9994   -1    3      Hz 
SOURce       [:SOURce]:FUNCtion:SHAPe?                           source1            9985   -1    4      Hz 
SOURce       [:SOURce]:FUNCtion[:SHAPe]?                         source1            9985   -1    5      Hz 
SOURce       [:SOURce]:FUNCtion:RAMP:SYMMetry                    source1            20     -1    2      Hz 
SOURce       [:SOURce]:FUNCtion:RAMP:SYMMetry?                   source1            20     -1    3      Hz 
SOURce       [:SOURce]:VOLTage[:LEVel][:IMMediate]:AMPLitude?    source1            17     -1    0      Vpp 
SOURce       [:SOURce]:VOLTage[:LEVel][:IMMediate][:AMPLitude]?  source1            17     -1    1      Vpp 
SOURce       [:SOURce]:VOLTage[:LEVel][:IMMediate]:OFFSet        source1            18     -1    0      VDC 
SOURce       [:SOURce]:VOLTage[:LEVel][:IMMediate]:OFFSet?       source1            18     -1    1      VDC 
SOURce       [:SOURce]:PULSe:DCYCle                              source1            21     -1    2      VDC 
SOURce       [:SOURce]:PULSe:DCYCle?                             source1            21     -1    3      VDC 
SOURce       [:SOURce]:MOD:TYPE                                  source1            10018  -1    6      VDC 
SOURce       [:SOURce]:MOD:TYPE?                                 source1            10018  -1    7      VDC 
SOURce       [:SOURce]:MOD:AM:DEPTh?                             source1            10023  -1    8      VDC 
SOURce       [:SOURce]:MOD:AM[:DEPTh]?                           source1            10023  -1    9      VDC 
SOURce       [:SOURce]:MOD:AM:INTernal:FREQuency                 source1            10020  -1    0      Hz 
SOURce       [:SOURce]:MOD:AM:INTernal:FREQuency?                source1            10020  -1    1      Hz 
SOURce       [:SOURce]:MOD:AM:INTernal:FUNCtion                  source1            10022  -1    10     Hz 
SOURce       [:SOURce]:MOD:AM:INTernal:FUNCtion?                 source1            10022  -1    11     Hz 
SOURce       [:SOURce]:MOD:FM:DEViation?                         source1            10024  -1    0      Hz 
SOURce       [:SOURce]:MOD:FM[:DEViation]?                       source1            10024  -1    1      Hz 
SOURce       [:SOURce]:MOD:FM:INTernal:FREQuency                 source1            10020  -1    0      Hz 
SOURce       [:SOURce]:MOD:FM:INTernal:FREQuency?                source1            10020  -1    1      Hz 
SOURce       [:SOURce]:MOD:FM:INTernal:FUNCtion                  source1            10022  -1    10     Hz 
SOURce       [:SOURce]:MOD:FM:INTernal:FUNCtion?                 source1            10022  -1    11     Hz 
SOURce       [:SOURce]:SWEep:TYPE                                source1            10009  -1    12     Hz 
SOURce       [:SOURce]:SWEep:TYPE?                               source1            10009  -1    13     Hz 
SOURce       [:SOURce]:SWEep:STIMe                               source1            10010  -1    14     Hz 
SOURce       [:SOURce]:SWEep:STIMe?                              source1            10010  -1    15     Hz 
SOURce       [:SOURce]:SWEep:BTIMe                               source1            10011  -1    14     Hz 
SOURce       [:SOURce]:SWEep:BTIMe?                              source1            10011  -1    15     Hz 
SOURce       [:SOURce]:BURSt:TYPE                                source1            10002  -1    16     Hz 
SOURce       [:SOURce]:BURSt:TYPE?                               source1            10002  -1    17     Hz 
SOURce       [:SOURce]:BURSt:CYCLes                              source1            10003  -1    8      Hz 
SOURce       [:SOURce]:BURSt:CYCLes?                             source1            10003  -1    9      Hz 
SOURce       [:SOURce]:BURSt:DELay                               source1            10007  -1    14     Hz 
SOURce       [:SOURce]:BURSt:DELay?                              source1            10007  -1    15     Hz 
SOURce       [:SOURce]:APPLy:NOISe                               source1            8      0     0      Hz 
SOURce       [:SOURce]:APPLy:PULSe                               source1            9      0     2      Hz 
SOURce       [:SOURce]:APPLy:RAMP                                source1            10     0     2      Hz 
SOURce       [:SOURce]:APPLy:SINusoid                            source1            11     0     2      Hz 
SOURce       [:SOURce]:APPLy:SQUare                              source1            12     0     2      Hz 
SOURce       [:SOURce]:APPLy:DC                                  source1            13     0     2      Hz 
SOURce       [:SOURce]:APPLy:USER                                source1            14     0     2      Hz 
SOURce       [:SOURce]:APPLy?                                    source1            15     -1    19     Hz 
SOURce       [:SOURce]:OUTPut:STATe?                             source1            9984   -1    20     Hz 
SOURce       [:SOURce]:OUTPut[:STATe]?                           source1            9984   -1    21     Hz 
SOURce       [:SOURce]:OUTPut:IMPedance                          source1            10000  -1    22     Hz 
SOURce       [:SOURce]:OUTPut:IMPedance?                         source1            10000  -1    23     Hz 
SOURce       [:SOURce]:OUTPut1:STATe?                            source1            9984   -1    20     Hz 
SOURce       [:SOURce]:OUTPut1[:STATe]?                          source1            9984   -1    21     Hz 
SOURce       [:SOURce]:OUTPut1:IMPedance                         source1            10000  -1    22     Hz 
SOURce       [:SOURce]:OUTPut1:IMPedance?                        source1            10000  -1    23     Hz 
SOURce       [:SOURce]:OUTPut2:STATe?                            source2            9984   -1    20     Hz 
SOURce       [:SOURce]:OUTPut2[:STATe]?                          source2            9984   -1    21     Hz 
SOURce       [:SOURce]:OUTPut2:IMPedance                         source2            10000  -1    22     Hz 
SOURce       [:SOURce]:OUTPut2:IMPedance?                        source2            10000  -1    23     Hz 
SOURce       :SOURce:CALibration:VCTXo                           source1            24     -1    8      Hz 
SOURce       :SOURce:CALibration:VCTXo?                          source1            24     -1    9      Hz 
SOURce       :SOURce:CALibration:PHASe                           source1            25     -1    8      Hz 
SOURce       :SOURce:CALibration:PHASe?                          source1            25     -1    9      Hz 
SOURce       :SOURce:CALibration:OFFSet                          source1            26     -1    8      Hz 
SOURce       :SOURce:CALibration:OFFSet?                         source1            26     -1    20     Hz 
SOURce       :SOURce:CALibration:DC                              source1            27     -1    8      Hz 
SOURce       :SOURce:CALibration:DC?                             source1            27     -1    20     Hz 
SOURce       :SOURce:CALibration:AMP                             source1            28     -1    8      Hz 
SOURce       :SOURce:CALibration:AMP?                            source1            28     -1    20     Hz 
SOURce       :SOURce:CALibration:SAVedata                        source1            29     -1    20     Hz 
SOURce       :SOURce:CALibration:DEFault                         source1            30     -1    20     Hz 
SOURce1      :SOURce1:FREQuency:FIXed?                           source1            16     -1    0      Hz 
SOURce1      :SOURce1:FREQuency[:FIXed]?                         source1            16     -1    1      Hz 
SOURce1      :SOURce1:PHASe:ADJust?                              source1            19     -1    2      Hz 
SOURce1      :SOURce1:PHASe[:ADJust]?                            source1            19     -1    3      Hz 
SOURce1      :SOURce1:PHASe:INITiate                             source1            9994   -1    3      Hz 
SOURce1      :SOURce1:FUNCtion:SHAPe?                            source1            9985   -1    4      Hz 
SOURce1      :SOURce1:FUNCtion[:SHAPe]?                          source1            9985   -1    5      Hz 
SOURce1      :SOURce1:FUNCtion:RAMP:SYMMetry                     source1            20     -1    2      Hz 
SOURce1      :SOURce1:FUNCtion:RAMP:SYMMetry?                    source1            20     -1    3      Hz 
SOURce1      :SOURce1:VOLTage[:LEVel][:IMMediate]:AMPLitude?     source1            17     -1    0      Vpp 
SOURce1      :SOURce1:VOLTage[:LEVel][:IMMediate][:AMPLitude]?   source1            17     -1    1      Vpp 
SOURce1      :SOURce1:VOLTage[:LEVel][:IMMediate]:OFFSet         source1            18     -1    0      VDC 
SOURce1      :SOURce1:VOLTage[:LEVel][:IMMediate]:OFFSet?        source1            18     -1    1      VDC 
SOURce1      :SOURce1:PULSe:DCYCle                               source1            21     -1    2      VDC 
SOURce1      :SOURce1:PULSe:DCYCle?                              source1            21     -1    3      VDC 
SOURce1      :SOURce1:MOD:TYPE                                   source1            10018  -1    6      VDC 
SOURce1      :SOURce1:MOD:TYPE?                                  source1            10018  -1    7      VDC 
SOURce1      :SOURce1:MOD:AM:DEPTh?                              source1            10023  -1    8      VDC 
SOURce1      :SOURce1:MOD:AM[:DEPTh]?                            source1            10023  -1    9      VDC 
SOURce1      :SOURce1:MOD:AM:INTernal:FREQuency                  source1            10020  -1    0      Hz 
SOURce1      :SOURce1:MOD:AM:INTernal:FREQuency?                 source1            10020  -1    1      Hz 
SOURce1      :SOURce1:MOD:AM:INTernal:FUNCtion                   source1            10022  -1    10     Hz 
SOURce1      :SOURce1:MOD:AM:INTernal:FUNCtion?                  source1            10022  -1    11     Hz 
SOURce1      :SOURce1:MOD:FM:DEViation?                          source1            10024  -1    0      Hz 
SOURce1      :SOURce1:MOD:FM[:DEViation]?                        source1            10024  -1    1      Hz 
SOURce1      :SOURce1:MOD:FM:INTernal:FREQuency                  source1            10020  -1    0      Hz 
SOURce1      :SOURce1:MOD:FM:INTernal:FREQuency?                 source1            10020  -1    1      Hz 
SOURce1      :SOURce1:MOD:FM:INTernal:FUNCtion                   source1            10022  -1    10     Hz 
SOURce1      :SOURce1:MOD:FM:INTernal:FUNCtion?                  source1            10022  -1    11     Hz 
SOURce1      :SOURce1:SWEep:TYPE                                 source1            10009  -1    12     Hz 
SOURce1      :SOURce1:SWEep:TYPE?                                source1            10009  -1    13     Hz 
SOURce1      :SOURce1:SWEep:STIMe                                source1            10010  -1    14     Hz 
SOURce1      :SOURce1:SWEep:STIMe?                               source1            10010  -1    15     Hz 
SOURce1      :SOURce1:SWEep:BTIMe                                source1            10011  -1    14     Hz 
SOURce1      :SOURce1:SWEep:BTIMe?                               source1            10011  -1    15     Hz 
SOURce1      :SOURce1:BURSt:TYPE                                 source1            10002  -1    16     Hz 
SOURce1      :SOURce1:BURSt:TYPE?                                source1            10002  -1    17     Hz 
SOURce1      :SOURce1:BURSt:CYCLes                               source1            10003  -1    8      Hz 
SOURce1      :SOURce1:BURSt:CYCLes?                              source1            10003  -1    9      Hz 
SOURce1      :SOURce1:BURSt:DELay                                source1            10007  -1    14     Hz 
SOURce1      :SOURce1:BURSt:DELay?                               source1            10007  -1    15     Hz 
SOURce1      :SOURce1:APPLy:NOISe                                source1            8      0     0      Hz 
SOURce1      :SOURce1:APPLy:PULSe                                source1            9      0     2      Hz 
SOURce1      :SOURce1:APPLy:RAMP                                 source1            10     0     2      Hz 
SOURce1      :SOURce1:APPLy:SINusoid                             source1            11     0     2      Hz 
SOURce1      :SOURce1:APPLy:SQUare                               source1            12     0     2      Hz 
SOURce1      :SOURce1:APPLy:DC                                   source1            13     0     2      Hz 
SOURce1      :SOURce1:APPLy:USER                                 source1            14     0     2      Hz 
SOURce1      :SOURce1:APPLy?                                     source1            15     -1    19     Hz 
SOURce1      :SOURce1:OUTPut:STATe?                              source1            9984   -1    20     Hz 
SOURce1      :SOURce1:OUTPut[:STATe]?                            source1            9984   -1    21     Hz 
SOURce1      :SOURce1:OUTPut:IMPedance                           source1            10000  -1    22     Hz 
SOURce1      :SOURce1:OUTPut:IMPedance?                          source1            10000  -1    23     Hz 
SOURce1      :SOURce1:OUTPut1:STATe?                             source1            9984   -1    20     Hz 
SOURce1      :SOURce1:OUTPut1[:STATe]?                           source1            9984   -1    21     Hz 
SOURce1      :SOURce1:OUTPut1:IMPedance                          source1            10000  -1    22     Hz 
SOURce1      :SOURce1:OUTPut1:IMPedance?                         source1            10000  -1    23     Hz 
SOURce1      :SOURce1:OUTPut2:STATe?                             source1            9984   -1    20     Hz 
SOURce1      :SOURce1:OUTPut2[:STATe]?                           source1            9984   -1    21     Hz 
SOURce1      :SOURce1:OUTPut2:IMPedance                          source1            10000  -1    22     Hz 
SOURce1      :SOURce1:OUTPut2:IMPedance?                         source1            10000  -1    23     Hz 
SOURce1      :SOURce1:CALibration:VCTXo                          source1            24     -1    8      Hz 
SOURce1      :SOURce1:CALibration:VCTXo?                         source1            24     -1    9      Hz 
SOURce1      :SOURce1:CALibration:PHASe                          source1            25     -1    8      Hz 
SOURce1      :SOURce1:CALibration:PHASe?                         source1            25     -1    9      Hz 
SOURce1      :SOURce1:CALibration:OFFSet                         source1            26     -1    8      Hz 
SOURce1      :SOURce1:CALibration:OFFSet?                        source1            26     -1    20     Hz 
SOURce1      :SOURce1:CALibration:DC                             source1            27     -1    8      Hz 
SOURce1      :SOURce1:CALibration:DC?                            source1            27     -1    20     Hz 
SOURce1      :SOURce1:CALibration:AMP                            source1            28     -1    8      Hz 
SOURce1      :SOURce1:CALibration:AMP?                           source1            28     -1    20     Hz 
SOURce1      :SOURce1:CALibration:SAVedata                       source1            29     -1    20     Hz 
SOURce1      :SOURce1:CALibration:DEFault                        source1            30     -1    20     Hz 
SOURce2      :SOURce2:FREQuency:FIXed?                           source2            16     -1    0      Hz 
SOURce2      :SOURce2:FREQuency[:FIXed]?                         source2            16     -1    1      Hz 
SOURce2      :SOURce2:PHASe:ADJust?                              source2            19     -1    2      Hz 
SOURce2      :SOURce2:PHASe[:ADJust]?                            source2            19     -1    3      Hz 
SOURce2      :SOURce2:PHASe:INITiate                             source2            9994   -1    3      Hz 
SOURce2      :SOURce2:FUNCtion:SHAPe?                            source2            9985   -1    4      Hz 
SOURce2      :SOURce2:FUNCtion[:SHAPe]?                          source2            9985   -1    5      Hz 
SOURce2      :SOURce2:FUNCtion:RAMP:SYMMetry                     source2            20     -1    2      Hz 
SOURce2      :SOURce2:FUNCtion:RAMP:SYMMetry?                    source2            20     -1    3      Hz 
SOURce2      :SOURce2:VOLTage[:LEVel][:IMMediate]:AMPLitude?     source2            17     -1    0      Vpp 
SOURce2      :SOURce2:VOLTage[:LEVel][:IMMediate][:AMPLitude]?   source2            17     -1    1      Vpp 
SOURce2      :SOURce2:VOLTage[:LEVel][:IMMediate]:OFFSet         source2            18     -1    0      VDC 
SOURce2      :SOURce2:VOLTage[:LEVel][:IMMediate]:OFFSet?        source2            18     -1    1      VDC 
SOURce2      :SOURce2:PULSe:DCYCle                               source2            21     -1    2      VDC 
SOURce2      :SOURce2:PULSe:DCYCle?                              source2            21     -1    3      VDC 
SOURce2      :SOURce2:MOD:TYPE                                   source2            10018  -1    6      VDC 
SOURce2      :SOURce2:MOD:TYPE?                                  source2            10018  -1    7      VDC 
SOURce2      :SOURce2:MOD:AM:DEPTh?                              source2            10023  -1    8      VDC 
SOURce2      :SOURce2:MOD:AM[:DEPTh]?                            source2            10023  -1    9      VDC 
SOURce2      :SOURce2:MOD:AM:INTernal:FREQuency                  source2            10020  -1    0      Hz 
SOURce2      :SOURce2:MOD:AM:INTernal:FREQuency?                 source2            10020  -1    1      Hz 
SOURce2      :SOURce2:MOD:AM:INTernal:FUNCtion                   source2            10022  -1    10     Hz 
SOURce2      :SOURce2:MOD:AM:INTernal:FUNCtion?                  source2            10022  -1    11     Hz 
SOURce2      :SOURce2:MOD:FM:DEViation?                          source2            10024  -1    0      Hz 
SOURce2      :SOURce2:MOD:FM[:DEViation]?                        source2            10024  -1    1      Hz 
SOURce2      :SOURce2:MOD:FM:INTernal:FREQuency                  source2            10020  -1    0      Hz 
SOURce2      :SOURce2:MOD:FM:INTernal:FREQuency?                 source2            10020  -1    1      Hz 
SOURce2      :SOURce2:MOD:FM:INTernal:FUNCtion                   source2            10022  -1    10     Hz 
SOURce2      :SOURce2:MOD:FM:INTernal:FUNCtion?                  source2            10022  -1    11     Hz 
SOURce2      :SOURce2:SWEep:TYPE                                 source2            10009  -1    12     Hz 
SOURce2      :SOURce2:SWEep:TYPE?                                source2            10009  -1    13     Hz 
SOURce2      :SOURce2:SWEep:STIMe                                source2            10010  -1    14     Hz 
SOURce2      :SOURce2:SWEep:STIMe?                               source2            10010  -1    15     Hz 
SOURce2      :SOURce2:SWEep:BTIMe                                source2            10011  -1    14     Hz 
SOURce2      :SOURce2:SWEep:BTIMe?                               source2            10011  -1    15     Hz 
SOURce2      :SOURce2:BURSt:TYPE                                 source2            10002  -1    16     Hz 
SOURce2      :SOURce2:BURSt:TYPE?                                source2            10002  -1    17     Hz 
SOURce2      :SOURce2:BURSt:CYCLes                               source2            10003  -1    8      Hz 
SOURce2      :SOURce2:BURSt:CYCLes?                              source2            10003  -1    9      Hz 
SOURce2      :SOURce2:BURSt:DELay                                source2            10007  -1    14     Hz 
SOURce2      :SOURce2:BURSt:DELay?                               source2            10007  -1    15     Hz 
SOURce2      :SOURce2:APPLy:NOISe                                source2            8      0     0      Hz 
SOURce2      :SOURce2:APPLy:PULSe                                source2            9      0     2      Hz 
SOURce2      :SOURce2:APPLy:RAMP                                 source2            10     0     2      Hz 
SOURce2      :SOURce2:APPLy:SINusoid                             source2            11     0     2      Hz 
SOURce2      :SOURce2:APPLy:SQUare                               source2            12     0     2      Hz 
SOURce2      :SOURce2:APPLy:DC                                   source2            13     0     2      Hz 
SOURce2      :SOURce2:APPLy:USER                                 source2            14     0     2      Hz 
SOURce2      :SOURce2:APPLy?                                     source2            15     -1    19     Hz 
SOURce2      :SOURce2:OUTPut:STATe?                              source2            9984   -1    20     Hz 
SOURce2      :SOURce2:OUTPut[:STATe]?                            source2            9984   -1    21     Hz 
SOURce2      :SOURce2:OUTPut:IMPedance                           source2            10000  -1    22     Hz 
SOURce2      :SOURce2:OUTPut:IMPedance?                          source2            10000  -1    23     Hz 
SOURce2      :SOURce2:OUTPut1:STATe?                             source2            9984   -1    20     Hz 
SOURce2      :SOURce2:OUTPut1[:STATe]?                           source2            9984   -1    21     Hz 
SOURce2      :SOURce2:OUTPut1:IMPedance                          source2            10000  -1    22     Hz 
SOURce2      :SOURce2:OUTPut1:IMPedance?                         source2            10000  -1    23     Hz 
SOURce2      :SOURce2:OUTPut2:STATe?                             source2            9984   -1    20     Hz 
SOURce2      :SOURce2:OUTPut2[:STATe]?                           source2            9984   -1    21     Hz 
SOURce2      :SOURce2:OUTPut2:IMPedance                          source2            10000  -1    22     Hz 
SOURce2      :SOURce2:OUTPut2:IMPedance?                         source2            10000  -1    23     Hz 
SOURce2      :SOURce2:CALibration:VCTXo                          source2            24     -1    8      Hz 
SOURce2      :SOURce2:CALibration:VCTXo?                         source2            24     -1    9      Hz 
SOURce2      :SOURce2:CALibration:PHASe                          source2            25     -1    8      Hz 
SOURce2      :SOURce2:CALibration:PHASe?                         source2            25     -1    9      Hz 
SOURce2      :SOURce2:CALibration:OFFSet                         source2            26     -1    8      Hz 
SOURce2      :SOURce2:CALibration:OFFSet?                        source2            26     -1    20     Hz 
SOURce2      :SOURce2:CALibration:DC                             source2            27     -1    8      Hz 
SOURce2      :SOURce2:CALibration:DC?                            source2            27     -1    20     Hz 
SOURce2      :SOURce2:CALibration:AMP                            source2            28     -1    8      Hz 
SOURce2      :SOURce2:CALibration:AMP?                           source2            28     -1    20     Hz 
SOURce2      :SOURce2:CALibration:SAVedata                       source2            29     -1    20     Hz 
SOURce2      :SOURce2:CALibration:DEFault                        source2            30     -1    20     Hz 
SYSTem       :SYSTem:AOUTput                                     utility            12041  -1    0     
SYSTem       :SYSTem:AOUTput?                                    utility            12041  -1    1     
SYSTem       :SYSTem:AUToscale                                   autoset            2      -1    2     
SYSTem       :SYSTem:AUToscale?                                  autoset            2      -1    3     
SYSTem       :SYSTem:BEEPer                                      utility            12034  -1    2     
SYSTem       :SYSTem:BEEPer?                                     utility            12034  -1    3     
SYSTem       :SYSTem:TICK                                        utility            35     -1    4     
SYSTem       :SYSTem:DATE                                        utility            41     -1    4     
SYSTem       :SYSTem:DATE?                                       utility            41     -1    5     
SYSTem       :SYSTem:ERRor[:NEXT]?                               commoncmd          16     -1    5     
SYSTem       :SYSTem:GAMount?                                    utility            53     -1    5     
SYSTem       :SYSTem:GPIB                                        ioset              12548  -1    4     
SYSTem       :SYSTem:GPIB?                                       ioset              12548  -1    5     
SYSTem       :SYSTem:KEY:PRESs                                   utility            26     -1    6     
SYSTem       :SYSTem:KEY:INCRease                                utility            27     -1    4     
SYSTem       :SYSTem:KEY:DECRease                                utility            28     -1    4     
SYSTem       :SYSTem:TOUCh                                       utility            29     -1    4     
SYSTem       :SYSTem:LANGuage                                    utility            12035  -1    8     
SYSTem       :SYSTem:LANGuage?                                   utility            12035  -1    9     
SYSTem       :SYSTem:OPTion:INSTall                              license            2      -1    10    
SYSTem       :SYSTem:OPTion:UNITem                               license            4      -1    11    
SYSTem       :SYSTem:OPTion:UNINstall                            license            5      -1    11    
SYSTem       :SYSTem:OPTion:STATus?                              license            1      -1    11    
SYSTem       :SYSTem:OPTion:VALid?                               license            1      -1    11    
SYSTem       :SYSTem:OPTion:LIST?                                help               7      -1    12    
SYSTem       :SYSTem:FLASh:WRITe                                 license            9      -1    13    
SYSTem       :SYSTem:PON                                         utility            12050  -1    14    
SYSTem       :SYSTem:PON?                                        utility            12050  -1    15    
SYSTem       :SYSTem:PSTatus                                     utility            12051  -1    16    
SYSTem       :SYSTem:PSTatus?                                    utility            12051  -1    17    
SYSTem       :SYSTem:RAMount?                                    utility            54     -1    5     
SYSTem       :SYSTem:RESet                                       utility            1      -1    5     
SYSTem       :SYSTem:SETup                                       storage            29     -1    10    
SYSTem       :SYSTem:SETup?                                      storage            28     -1    12    
SYSTem       :SYSTem:SSAVer:TIME                                 utility            58     -1    10    
SYSTem       :SYSTem:SSAVer:TIME?                                utility            58     -1    12    
SYSTem       :SYSTem:TIME                                        utility            42     -1    4     
SYSTem       :SYSTem:TIME?                                       utility            42     -1    5     
SYSTem       :SYSTem:VERSion?                                    utility            55     -1    12    
SYSTem       :SYSTem:SCINfo?                                     utility            43     -1    10    
SYSTem       :SYSTem:LOCKed                                      utility            12052  -1    2     
SYSTem       :SYSTem:LOCKed?                                     utility            12052  -1    3     
SYSTem       :SYSTem:MODules?                                    utility            56     -1    12    
SYSTem       :SYSTem:PRES                                        utility            37     -1    19    
SYSTem       :SYSTem:PRES?                                       utility            37     -1    20    
SYSTem       :SYSTem:LABel                                       utility            44     -1    10    
SYSTem       :SYSTem:DGSTatus?                                   utility            57     -1    3     
SYSTem       :SYSTem:RCLock                                      utility            12087  -1    21    
SYSTem       :SYSTem:RCLock?                                     utility            12087  -1    22    
SYSTem       :VENDor:CONFigure                                   utility            39     -1    13    
SYSTem       :VENDor:CONFigure?                                  utility            39     -1    23    
TIMebase     :TIMebase:DELay:ENABle                              hori               1281   -1    0     
TIMebase     :TIMebase:DELay:ENABle?                             hori               1281   -1    1     
TIMebase     :TIMebase:DELay:OFFSet                              hori               1299   -1    2      s 
TIMebase     :TIMebase:DELay:OFFSet?                             hori               1299   -1    3      s 
TIMebase     :TIMebase:DELay:SCALe                               hori               1298   -1    2      sdiv 
TIMebase     :TIMebase:DELay:SCALe?                              hori               1298   -1    3      sdiv 
TIMebase     :TIMebase[:MAIN]:OFFSet?                            hori               30     -1    2      s 
TIMebase     :TIMebase[:MAIN][:OFFSet]?                          hori               1297   -1    3      s 
TIMebase     :TIMebase[:MAIN]:SCALe                              hori               29     -1    2      sdiv 
TIMebase     :TIMebase[:MAIN]:SCALe?                             hori               1296   -1    3      sdiv 
TIMebase     :TIMebase:MODE                                      hori               1280   -1    4      sdiv 
TIMebase     :TIMebase:MODE?                                     hori               1280   -1    5      sdiv 
TIMebase     :TIMebase:HREFerence:MODE                           hori               1302   -1    6      sdiv 
TIMebase     :TIMebase:HREFerence:MODE?                          hori               1302   -1    7      sdiv 
TIMebase     :TIMebase:HREFerence:POSition                       hori               1303   -1    8      sdiv 
TIMebase     :TIMebase:HREFerence:POSition?                      hori               1303   -1    9      sdiv 
TIMebase     :TIMebase:VERNier                                   hori               1291   -1    0      sdiv 
TIMebase     :TIMebase:VERNier?                                  hori               1291   -1    1      sdiv 
TIMebase     :TIMebase:HOTKeys                                   hori               1292   -1    10     sdiv 
TIMebase     :TIMebase:STATus?                                   hori               1292   -1    1      sdiv 
TIMebase     :AUToscale                                          hori               26     -1    1      sdiv 
TRIGger      :TRIGger:MODE                                       trigger            1793   -1    0     
TRIGger      :TRIGger:MODE?                                      trigger            1793   -1    1     
TRIGger      :TRIGger:COUPling                                   trigger.edge       1820   -1    2     
TRIGger      :TRIGger:COUPling?                                  trigger.edge       1820   -1    3     
TRIGger      :TRIGger:STATus?                                    hori               12     -1    4     
TRIGger      :TRIGger:SWEep                                      trigger            1801   -1    5     
TRIGger      :TRIGger:SWEep?                                     trigger            1801   -1    6     
TRIGger      :TRIGger:HOLDoff                                    trigger            1821   -1    7      s 
TRIGger      :TRIGger:HOLDoff?                                   trigger            1821   -1    8      s 
TRIGger      :TRIGger:NREJect                                    trigger.edge       1822   -1    9      s 
TRIGger      :TRIGger:NREJect?                                   trigger.edge       1822   -1    10     s 
TRIGger      :TRIGger:POSition?                                  hori               1295   -1    11     s 
TRIGger      :TRIGger:EDGE:SOURce                                trigger.edge       1795   -1    12     s 
TRIGger      :TRIGger:EDGE:SOURce?                               trigger.edge       1795   -1    13     s 
TRIGger      :TRIGger:EDGE:SLOPe                                 trigger.edge       1799   -1    14     s 
TRIGger      :TRIGger:EDGE:SLOPe?                                trigger.edge       1799   -1    15     s 
TRIGger      :TRIGger:EDGE:LEVel                                 trigger            1972   -1    16     Vpp 
TRIGger      :TRIGger:EDGE:LEVel?                                trigger            1972   -1    17     Vpp 
TRIGger      :TRIGger:PULSe:SOURce                               trigger.pulse      1797   -1    18     Vpp 
TRIGger      :TRIGger:PULSe:SOURce?                              trigger.pulse      1797   -1    19     Vpp 
TRIGger      :TRIGger:PULSe:WHEN                                 trigger.pulse      1827   -1    20     Vpp 
TRIGger      :TRIGger:PULSe:WHEN?                                trigger.pulse      1827   -1    21     Vpp 
TRIGger      :TRIGger:PULSe:WIDTh                                trigger.pulse      1978   -1    7      s 
TRIGger      :TRIGger:PULSe:WIDTh?                               trigger.pulse      1978   -1    8      s 
TRIGger      :TRIGger:PULSe:UWIDth                               trigger.pulse      1824   -1    7      s 
TRIGger      :TRIGger:PULSe:UWIDth?                              trigger.pulse      1824   -1    8      s 
TRIGger      :TRIGger:PULSe:LWIDth                               trigger.pulse      1825   -1    7      s 
TRIGger      :TRIGger:PULSe:LWIDth?                              trigger.pulse      1825   -1    8      s 
TRIGger      :TRIGger:PULSe:LEVel                                trigger            1972   -1    16     s 
TRIGger      :TRIGger:PULSe:LEVel?                               trigger            1972   -1    17     s 
TRIGger      :TRIGger:SLOPe:SOURce                               trigger.slope      1798   -1    22     s 
TRIGger      :TRIGger:SLOPe:SOURce?                              trigger.slope      1798   -1    23     s 
TRIGger      :TRIGger:SLOPe:WHEN                                 trigger.slope      1828   -1    20     s 
TRIGger      :TRIGger:SLOPe:WHEN?                                trigger.slope      1828   -1    21     s 
TRIGger      :TRIGger:SLOPe:TIME                                 trigger.slope      1979   -1    7      s 
TRIGger      :TRIGger:SLOPe:TIME?                                trigger.slope      1979   -1    8      s 
TRIGger      :TRIGger:SLOPe:TUPPer                               trigger.slope      1824   -1    7      s 
TRIGger      :TRIGger:SLOPe:TUPPer?                              trigger.slope      1824   -1    8      s 
TRIGger      :TRIGger:SLOPe:TLOWer                               trigger.slope      1825   -1    7      s 
TRIGger      :TRIGger:SLOPe:TLOWer?                              trigger.slope      1825   -1    8      s 
TRIGger      :TRIGger:SLOPe:WINDow                               trigger.slope      1829   -1    24     s 
TRIGger      :TRIGger:SLOPe:WINDow?                              trigger.slope      1829   -1    25     s 
TRIGger      :TRIGger:SLOPe:ALEVel                               trigger.slope      1973   -1    16     s 
TRIGger      :TRIGger:SLOPe:ALEVel?                              trigger.slope      1973   -1    17     s 
TRIGger      :TRIGger:SLOPe:BLEVel                               trigger.slope      1974   -1    16     s 
TRIGger      :TRIGger:SLOPe:BLEVel?                              trigger.slope      1974   -1    17     s 
TRIGger      :TRIGger:VIDeo:SOURce                               trigger.video      1798   -1    22     s 
TRIGger      :TRIGger:VIDeo:SOURce?                              trigger.video      1798   -1    23     s 
TRIGger      :TRIGger:VIDeo:POLarity                             trigger.video      1823   -1    26     s 
TRIGger      :TRIGger:VIDeo:POLarity?                            trigger.video      1823   -1    27     s 
TRIGger      :TRIGger:VIDeo:MODE                                 trigger.video      1830   -1    28     s 
TRIGger      :TRIGger:VIDeo:MODE?                                trigger.video      1830   -1    29     s 
TRIGger      :TRIGger:VIDeo:LINE                                 trigger.video      1832   -1    30     s 
TRIGger      :TRIGger:VIDeo:LINE?                                trigger.video      1832   -1    31     s 
TRIGger      :TRIGger:VIDeo:STANdard                             trigger.video      1831   -1    32     s 
TRIGger      :TRIGger:VIDeo:STANdard?                            trigger.video      1831   -1    33     s 
TRIGger      :TRIGger:VIDeo:LEVel                                trigger            1972   -1    16     s 
TRIGger      :TRIGger:VIDeo:LEVel?                               trigger            1972   -1    17     s 
TRIGger      :TRIGger:PATTern:PATTern                            trigger.pattern    1834   1     34     s 
TRIGger      :TRIGger:PATTern:PATTern?                           trigger.pattern    2019   -1    35     s 
TRIGger      :TRIGger:PATTern:LEVel                              trigger.pattern    1972   1     16     s 
TRIGger      :TRIGger:PATTern:LEVel?                             trigger.pattern    1972   0     18     s 
TRIGger      :TRIGger:PATTern:SOURce                             trigger.pattern    1797   -1    18     s 
TRIGger      :TRIGger:PATTern:SOURce?                            trigger.pattern    1797   -1    19     s 
TRIGger      :TRIGger:DURation:SOURce                            trigger.duration   1797   -1    18     s 
TRIGger      :TRIGger:DURation:SOURce?                           trigger.duration   1797   -1    19     s 
TRIGger      :TRIGger:DURation:TYPE                              trigger.duration   1834   1     36     s 
TRIGger      :TRIGger:DURation:TYPE?                             trigger.duration   2020   -1    35     s 
TRIGger      :TRIGger:DURation:WHEN                              trigger.duration   1837   -1    37     s 
TRIGger      :TRIGger:DURation:WHEN?                             trigger.duration   1837   -1    38     s 
TRIGger      :TRIGger:DURation:TUPPer                            trigger.duration   1824   -1    7      s 
TRIGger      :TRIGger:DURation:TUPPer?                           trigger.duration   1824   -1    8      s 
TRIGger      :TRIGger:DURation:TLOWer                            trigger.duration   1825   -1    7      s 
TRIGger      :TRIGger:DURation:TLOWer?                           trigger.duration   1825   -1    8      s 
TRIGger      :TRIGger:DURation:LEVel                             trigger.duration   1972   1     16     s 
TRIGger      :TRIGger:DURation:LEVel?                            trigger.duration   1972   0     18     s 
TRIGger      :TRIGger:TIMeout:SOURce                             trigger.timeout    1797   -1    18     s 
TRIGger      :TRIGger:TIMeout:SOURce?                            trigger.timeout    1797   -1    19     s 
TRIGger      :TRIGger:TIMeout:SLOPe                              trigger.timeout    1799   -1    14     s 
TRIGger      :TRIGger:TIMeout:SLOPe?                             trigger.timeout    1799   -1    15     s 
TRIGger      :TRIGger:TIMeout:TIME                               trigger.timeout    1838   -1    7      s 
TRIGger      :TRIGger:TIMeout:TIME?                              trigger.timeout    1838   -1    8      s 
TRIGger      :TRIGger:TIMeout:LEVel                              trigger            1972   -1    16     s 
TRIGger      :TRIGger:TIMeout:LEVel?                             trigger            1972   -1    17     s 
TRIGger      :TRIGger:RUNT:SOURce                                trigger.runt       1798   -1    22     s 
TRIGger      :TRIGger:RUNT:SOURce?                               trigger.runt       1798   -1    23     s 
TRIGger      :TRIGger:RUNT:POLarity                              trigger.runt       1823   -1    26     s 
TRIGger      :TRIGger:RUNT:POLarity?                             trigger.runt       1823   -1    27     s 
TRIGger      :TRIGger:RUNT:WHEN                                  trigger.runt       1839   -1    39     s 
TRIGger      :TRIGger:RUNT:WHEN?                                 trigger.runt       1839   -1    40     s 
TRIGger      :TRIGger:RUNT:WUPPer                                trigger.runt       1824   -1    7      s 
TRIGger      :TRIGger:RUNT:WUPPer?                               trigger.runt       1824   -1    8      s 
TRIGger      :TRIGger:RUNT:WLOWer                                trigger.runt       1825   -1    7      s 
TRIGger      :TRIGger:RUNT:WLOWer?                               trigger.runt       1825   -1    8      s 
TRIGger      :TRIGger:RUNT:ALEVel                                trigger.runt       1973   -1    16     s 
TRIGger      :TRIGger:RUNT:ALEVel?                               trigger.runt       1973   -1    17     s 
TRIGger      :TRIGger:RUNT:BLEVel                                trigger.runt       1974   -1    16     s 
TRIGger      :TRIGger:RUNT:BLEVel?                               trigger.runt       1974   -1    17     s 
TRIGger      :TRIGger:WINDows:SOURce                             trigger.over       1798   -1    22     s 
TRIGger      :TRIGger:WINDows:SOURce?                            trigger.over       1798   -1    23     s 
TRIGger      :TRIGger:WINDows:SLOPe                              trigger.over       1845   -1    41     s 
TRIGger      :TRIGger:WINDows:SLOPe?                             trigger.over       1845   -1    42     s 
TRIGger      :TRIGger:WINDows:POSition                           trigger.over       1843   -1    43     s 
TRIGger      :TRIGger:WINDows:POSition?                          trigger.over       1843   -1    44     s 
TRIGger      :TRIGger:WINDows:TIME                               trigger.over       1844   -1    7      s 
TRIGger      :TRIGger:WINDows:TIME?                              trigger.over       1844   -1    8      s 
TRIGger      :TRIGger:WINDows:ALEVel                             trigger.over       1973   -1    16     s 
TRIGger      :TRIGger:WINDows:ALEVel?                            trigger.over       1973   -1    17     s 
TRIGger      :TRIGger:WINDows:BLEVel                             trigger.over       1974   -1    16     s 
TRIGger      :TRIGger:WINDows:BLEVel?                            trigger.over       1974   -1    17     s 
TRIGger      :TRIGger:DELay:SA                                   trigger.delay      1847   -1    18     s 
TRIGger      :TRIGger:DELay:SA?                                  trigger.delay      1847   -1    19     s 
TRIGger      :TRIGger:DELay:SLOPa                                trigger.delay      1848   -1    26     s 
TRIGger      :TRIGger:DELay:SLOPa?                               trigger.delay      1848   -1    27     s 
TRIGger      :TRIGger:DELay:SB                                   trigger.delay      1849   -1    18     s 
TRIGger      :TRIGger:DELay:SB?                                  trigger.delay      1849   -1    19     s 
TRIGger      :TRIGger:DELay:SLOPb                                trigger.delay      1850   -1    26     s 
TRIGger      :TRIGger:DELay:SLOPb?                               trigger.delay      1850   -1    27     s 
TRIGger      :TRIGger:DELay:TYPE                                 trigger.delay      1846   -1    45     s 
TRIGger      :TRIGger:DELay:TYPE?                                trigger.delay      1846   -1    46     s 
TRIGger      :TRIGger:DELay:TUPPer                               trigger.delay      1824   -1    7      s 
TRIGger      :TRIGger:DELay:TUPPer?                              trigger.delay      1824   -1    8      s 
TRIGger      :TRIGger:DELay:TLOWer                               trigger.delay      1825   -1    7      s 
TRIGger      :TRIGger:DELay:TLOWer?                              trigger.delay      1825   -1    8      s 
TRIGger      :TRIGger:DELay:ALEVel                               trigger.delay      1973   -1    16     s 
TRIGger      :TRIGger:DELay:ALEVel?                              trigger.delay      1973   -1    17     s 
TRIGger      :TRIGger:DELay:BLEVel                               trigger.delay      1974   -1    16     s 
TRIGger      :TRIGger:DELay:BLEVel?                              trigger.delay      1974   -1    17     s 
TRIGger      :TRIGger:SHOLd:DSRC                                 trigger.setup      1852   -1    18     s 
TRIGger      :TRIGger:SHOLd:DSRC?                                trigger.setup      1852   -1    19     s 
TRIGger      :TRIGger:SHOLd:CSRC                                 trigger.setup      1853   -1    18     s 
TRIGger      :TRIGger:SHOLd:CSRC?                                trigger.setup      1853   -1    19     s 
TRIGger      :TRIGger:SHOLd:SLOPe                                trigger.setup      1826   -1    26     s 
TRIGger      :TRIGger:SHOLd:SLOPe?                               trigger.setup      1826   -1    27     s 
TRIGger      :TRIGger:SHOLd:PATTern                              trigger.setup      1854   -1    47     s 
TRIGger      :TRIGger:SHOLd:PATTern?                             trigger.setup      1854   -1    48     s 
TRIGger      :TRIGger:SHOLd:TYPE                                 trigger.setup      1855   -1    49     s 
TRIGger      :TRIGger:SHOLd:TYPE?                                trigger.setup      1855   -1    50     s 
TRIGger      :TRIGger:SHOLd:STIMe                                trigger.setup      1856   -1    7      s 
TRIGger      :TRIGger:SHOLd:STIMe?                               trigger.setup      1856   -1    8      s 
TRIGger      :TRIGger:SHOLd:HTIMe                                trigger.setup      1857   -1    7      s 
TRIGger      :TRIGger:SHOLd:HTIMe?                               trigger.setup      1857   -1    8      s 
TRIGger      :TRIGger:SHOLd:DLEVel                               trigger.setup      1973   -1    16     s 
TRIGger      :TRIGger:SHOLd:DLEVel?                              trigger.setup      1973   -1    17     s 
TRIGger      :TRIGger:SHOLd:CLEVel                               trigger.setup      1974   -1    16     s 
TRIGger      :TRIGger:SHOLd:CLEVel?                              trigger.setup      1974   -1    17     s 
TRIGger      :TRIGger:NEDGe:SOURce                               trigger.nth        1797   -1    18     s 
TRIGger      :TRIGger:NEDGe:SOURce?                              trigger.nth        1797   -1    19     s 
TRIGger      :TRIGger:NEDGe:SLOPe                                trigger.nth        1826   -1    26     s 
TRIGger      :TRIGger:NEDGe:SLOPe?                               trigger.nth        1826   -1    27     s 
TRIGger      :TRIGger:NEDGe:IDLE                                 trigger.nth        1858   -1    7      s 
TRIGger      :TRIGger:NEDGe:IDLE?                                trigger.nth        1858   -1    8      s 
TRIGger      :TRIGger:NEDGe:EDGE                                 trigger.nth        1859   -1    30     s 
TRIGger      :TRIGger:NEDGe:EDGE?                                trigger.nth        1859   -1    31     s 
TRIGger      :TRIGger:NEDGe:LEVel                                trigger            1972   -1    16     s 
TRIGger      :TRIGger:NEDGe:LEVel?                               trigger            1972   -1    17     s 
TRIGger      :TRIGger:RS232:SOURce                               trigger.rs232      1797   -1    18     s 
TRIGger      :TRIGger:RS232:SOURce?                              trigger.rs232      1797   -1    19     s 
TRIGger      :TRIGger:RS232:WHEN                                 trigger.rs232      1861   -1    51     s 
TRIGger      :TRIGger:RS232:WHEN?                                trigger.rs232      1861   -1    52     s 
TRIGger      :TRIGger:RS232:PARity                               trigger.rs232      1864   -1    53     s 
TRIGger      :TRIGger:RS232:PARity?                              trigger.rs232      1864   -1    54     s 
TRIGger      :TRIGger:RS232:STOP                                 trigger.rs232      1863   -1    55     s 
TRIGger      :TRIGger:RS232:STOP?                                trigger.rs232      1863   -1    56     s 
TRIGger      :TRIGger:RS232:DATA                                 trigger.rs232      1868   -1    30     s 
TRIGger      :TRIGger:RS232:DATA?                                trigger.rs232      1868   -1    31     s 
TRIGger      :TRIGger:RS232:WIDTh                                trigger.rs232      1867   -1    57     s 
TRIGger      :TRIGger:RS232:WIDTh?                               trigger.rs232      1867   -1    58     s 
TRIGger      :TRIGger:RS232:BAUD                                 trigger.rs232      1865   -1    30     bps 
TRIGger      :TRIGger:RS232:BAUD?                                trigger.rs232      1865   -1    31     bps 
TRIGger      :TRIGger:RS232:BUSer                                trigger.rs232      1865   -1    30     bps 
TRIGger      :TRIGger:RS232:BUSer?                               trigger.rs232      1865   -1    31     bps 
TRIGger      :TRIGger:RS232:LEVel                                trigger            1972   -1    16     bps 
TRIGger      :TRIGger:RS232:LEVel?                               trigger            1972   -1    17     bps 
TRIGger      :TRIGger:IIC:SCL                                    trigger.i2c        1869   -1    18     bps 
TRIGger      :TRIGger:IIC:SCL?                                   trigger.i2c        1869   -1    19     bps 
TRIGger      :TRIGger:IIC:SDA                                    trigger.i2c        1870   -1    18     bps 
TRIGger      :TRIGger:IIC:SDA?                                   trigger.i2c        1870   -1    19     bps 
TRIGger      :TRIGger:IIC:WHEN                                   trigger.i2c        1871   -1    59     bps 
TRIGger      :TRIGger:IIC:WHEN?                                  trigger.i2c        1871   -1    60     bps 
TRIGger      :TRIGger:IIC:AWIDth                                 trigger.i2c        1872   -1    61     bps 
TRIGger      :TRIGger:IIC:AWIDth?                                trigger.i2c        1872   -1    62     bps 
TRIGger      :TRIGger:IIC:ADDRess                                trigger.i2c        1874   -1    30     bps 
TRIGger      :TRIGger:IIC:ADDRess?                               trigger.i2c        1874   -1    31     bps 
TRIGger      :TRIGger:IIC:DIRection                              trigger.i2c        1879   -1    63     bps 
TRIGger      :TRIGger:IIC:DIRection?                             trigger.i2c        1879   -1    64     bps 
TRIGger      :TRIGger:IIC:DATA                                   trigger.i2c        1877   -1    65     bps 
TRIGger      :TRIGger:IIC:DATA?                                  trigger.i2c        1877   -1    31     bps 
TRIGger      :TRIGger:IIC:CLEVel                                 trigger.i2c        1975   -1    16     bps 
TRIGger      :TRIGger:IIC:CLEVel?                                trigger.i2c        1975   -1    17     bps 
TRIGger      :TRIGger:IIC:DLEVel                                 trigger.i2c        1976   -1    16     bps 
TRIGger      :TRIGger:IIC:DLEVel?                                trigger.i2c        1976   -1    17     bps 
TRIGger      :TRIGger:CAN:BAUD                                   trigger.can        1904   -1    30     bs 
TRIGger      :TRIGger:CAN:BAUD?                                  trigger.can        1904   -1    31     bs 
TRIGger      :TRIGger:CAN:SOURce                                 trigger.can        1797   -1    18     bs 
TRIGger      :TRIGger:CAN:SOURce?                                trigger.can        1797   -1    19     bs 
TRIGger      :TRIGger:CAN:STYPe                                  trigger.can        1903   -1    66     bs 
TRIGger      :TRIGger:CAN:STYPe?                                 trigger.can        1903   -1    67     bs 
TRIGger      :TRIGger:CAN:WHEN                                   trigger.can        1896   -1    68     bs 
TRIGger      :TRIGger:CAN:WHEN?                                  trigger.can        1896   -1    69     bs 
TRIGger      :TRIGger:CAN:SPOint                                 trigger.can        1906   -1    30     bs 
TRIGger      :TRIGger:CAN:SPOint?                                trigger.can        1906   -1    31     bs 
TRIGger      :TRIGger:CAN:LEVel                                  trigger            1972   -1    16     bs 
TRIGger      :TRIGger:CAN:LEVel?                                 trigger            1972   -1    17     bs 
TRIGger      :TRIGger:SPI:CLEVel                                 trigger.spi        1975   -1    16     bs 
TRIGger      :TRIGger:SPI:CLEVel?                                trigger.spi        1975   -1    17     bs 
TRIGger      :TRIGger:SPI:DLEVel                                 trigger.spi        1976   -1    16     bs 
TRIGger      :TRIGger:SPI:DLEVel?                                trigger.spi        1976   -1    17     bs 
TRIGger      :TRIGger:SPI:CS                                     trigger.spi        1886   -1    18     bs 
TRIGger      :TRIGger:SPI:CS?                                    trigger.spi        1886   -1    19     bs 
TRIGger      :TRIGger:SPI:DATA                                   trigger.spi        1893   -1    65     bs 
TRIGger      :TRIGger:SPI:DATA?                                  trigger.spi        1893   -1    31     bs 
TRIGger      :TRIGger:SPI:MODE                                   trigger.spi        1889   -1    70     bs 
TRIGger      :TRIGger:SPI:MODE?                                  trigger.spi        1889   -1    71     bs 
TRIGger      :TRIGger:SPI:SCL                                    trigger.spi        1884   -1    18     bs 
TRIGger      :TRIGger:SPI:SCL?                                   trigger.spi        1884   -1    19     bs 
TRIGger      :TRIGger:SPI:SDA                                    trigger.spi        1885   -1    18     bs 
TRIGger      :TRIGger:SPI:SDA?                                   trigger.spi        1885   -1    19     bs 
TRIGger      :TRIGger:SPI:SLEVel                                 trigger.spi        1977   -1    16     bs 
TRIGger      :TRIGger:SPI:SLEVel?                                trigger.spi        1977   -1    17     bs 
TRIGger      :TRIGger:SPI:SLOPe                                  trigger.spi        1826   -1    26     bs 
TRIGger      :TRIGger:SPI:SLOPe?                                 trigger.spi        1826   -1    27     bs 
TRIGger      :TRIGger:SPI:TIMeout                                trigger.spi        1887   -1    7      s 
TRIGger      :TRIGger:SPI:TIMeout?                               trigger.spi        1887   -1    8      s 
TRIGger      :TRIGger:SPI:WHEN                                   trigger.spi        1888   -1    72     s 
TRIGger      :TRIGger:SPI:WHEN?                                  trigger.spi        1888   -1    73     s 
TRIGger      :TRIGger:SPI:WIDTh                                  trigger.spi        1891   -1    30     s 
TRIGger      :TRIGger:SPI:WIDTh?                                 trigger.spi        1891   -1    31     s 
TRIGger      :TRIGger:FLEXray:BAUD                               trigger.flexray    1942   -1    30     bs 
TRIGger      :TRIGger:FLEXray:BAUD?                              trigger.flexray    1942   -1    31     bs 
TRIGger      :TRIGger:FLEXray:SOURce                             trigger.flexray    1797   -1    18     bs 
TRIGger      :TRIGger:FLEXray:SOURce?                            trigger.flexray    1797   -1    19     bs 
TRIGger      :TRIGger:FLEXray:WHEN                               trigger.flexray    1935   -1    74     bs 
TRIGger      :TRIGger:FLEXray:WHEN?                              trigger.flexray    1935   -1    75     bs 
TRIGger      :TRIGger:FLEXray:LEVel                              trigger            1972   -1    16     bs 
TRIGger      :TRIGger:FLEXray:LEVel?                             trigger            1972   -1    17     bs 
TRIGger      :TRIGger:IIS:ALIGnment                              trigger.i2s        1932   -1    76     bs 
TRIGger      :TRIGger:IIS:ALIGnment?                             trigger.i2s        1932   -1    77     bs 
TRIGger      :TRIGger:IIS:CLOCk:SLOPe                            trigger.i2s        1921   -1    78     bs 
TRIGger      :TRIGger:IIS:CLOCk:SLOPe?                           trigger.i2s        1921   -1    79     bs 
TRIGger      :TRIGger:IIS:SOURce:CLOCk                           trigger.i2s        1920   -1    18     bs 
TRIGger      :TRIGger:IIS:SOURce:CLOCk?                          trigger.i2s        1920   -1    19     bs 
TRIGger      :TRIGger:IIS:SOURce:DATA                            trigger.i2s        1924   -1    18     bs 
TRIGger      :TRIGger:IIS:SOURce:DATA?                           trigger.i2s        1924   -1    19     bs 
TRIGger      :TRIGger:IIS:SOURce:WSELect                         trigger.i2s        1922   -1    18     bs 
TRIGger      :TRIGger:IIS:SOURce:WSELect?                        trigger.i2s        1922   -1    19     bs 
TRIGger      :TRIGger:IIS:WHEN                                   trigger.i2s        1925   -1    80     bs 
TRIGger      :TRIGger:IIS:WHEN?                                  trigger.i2s        1925   -1    81     bs 
TRIGger      :TRIGger:IIS:AUDio                                  trigger.i2s        1923   -1    82     bs 
TRIGger      :TRIGger:IIS:AUDio?                                 trigger.i2s        1923   -1    83     bs 
TRIGger      :TRIGger:IIS:DATA                                   trigger.i2s        2017   -1    65     bs 
TRIGger      :TRIGger:IIS:DATA?                                  trigger.i2s        2017   -1    31     bs 
TRIGger      :TRIGger:LIN:SOURce                                 trigger.lin        1797   -1    18     bs 
TRIGger      :TRIGger:LIN:SOURce?                                trigger.lin        1797   -1    19     bs 
TRIGger      :TRIGger:LIN:ID                                     trigger.lin        1912   -1    30     bs 
TRIGger      :TRIGger:LIN:ID?                                    trigger.lin        1912   -1    31     bs 
TRIGger      :TRIGger:LIN:BAUD                                   trigger.lin        1916   -1    30     bs 
TRIGger      :TRIGger:LIN:BAUD?                                  trigger.lin        1916   -1    31     bs 
TRIGger      :TRIGger:LIN:STANdard                               trigger.lin        1915   -1    84     bs 
TRIGger      :TRIGger:LIN:STANdard?                              trigger.lin        1915   -1    85     bs 
TRIGger      :TRIGger:LIN:SAMPlepoint                            trigger.lin        1918   -1    30     bs 
TRIGger      :TRIGger:LIN:SAMPlepoint?                           trigger.lin        1918   -1    31     bs 
TRIGger      :TRIGger:LIN:WHEN                                   trigger.lin        1909   -1    86     bs 
TRIGger      :TRIGger:LIN:WHEN?                                  trigger.lin        1909   -1    87     bs 
TRIGger      :TRIGger:LIN:LEVel                                  trigger            1972   -1    16     bs 
TRIGger      :TRIGger:LIN:LEVel?                                 trigger            1972   -1    17     bs 
TRIGger      :TRIGger:M1553:SOURce                               trigger.1553b      1798   -1    22     bs 
TRIGger      :TRIGger:M1553:SOURce?                              trigger.1553b      1798   -1    23     bs 
TRIGger      :TRIGger:M1553:WHEN                                 trigger.1553b      1951   -1    88     bs 
TRIGger      :TRIGger:M1553:WHEN?                                trigger.1553b      1951   -1    89     bs 
TRIGger      :TRIGger:M1553:POLarity                             trigger.1553b      1823   -1    26     bs 
TRIGger      :TRIGger:M1553:POLarity?                            trigger.1553b      1823   -1    27     bs 
TRIGger      :TRIGger:M1553:ALEVel                               trigger.1553b      1973   -1    16     bs 
TRIGger      :TRIGger:M1553:ALEVel?                              trigger.1553b      1973   -1    17     bs 
TRIGger      :TRIGger:M1553:BLEVel                               trigger.1553b      1974   -1    16     bs 
TRIGger      :TRIGger:M1553:BLEVel?                              trigger.1553b      1974   -1    17     bs 
TRIGger      :TFORce                                             trigger            1971   -1    17     bs 
WAVeform     :WAVeform:SOURce                                    wfmdata            1      -1    0     
WAVeform     :WAVeform:SOURce?                                   wfmdata            1      -1    1     
WAVeform     :WAVeform:MODE                                      wfmdata            2      -1    2     
WAVeform     :WAVeform:MODE?                                     wfmdata            2      -1    3     
WAVeform     :WAVeform:FORMat                                    wfmdata            3      -1    4     
WAVeform     :WAVeform:FORMat?                                   wfmdata            3      -1    5     
WAVeform     :WAVeform:POINts                                    wfmdata            7      -1    6     
WAVeform     :WAVeform:POINts?                                   wfmdata            7      -1    7     
WAVeform     :WAVeform:DATA?                                     wfmdata            6      -1    8     
WAVeform     :WAVeform:XINCrement?                               wfmdata            8      -1    9      s 
WAVeform     :WAVeform:XORigin?                                  wfmdata            9      -1    9      s 
WAVeform     :WAVeform:XREFerence?                               wfmdata            10     -1    7      s 
WAVeform     :WAVeform:YINCrement?                               wfmdata            11     -1    10     s 
WAVeform     :WAVeform:YORigin?                                  wfmdata            12     -1    7      s 
WAVeform     :WAVeform:YREFerence?                               wfmdata            13     -1    7      s 
WAVeform     :WAVeform:STARt                                     wfmdata            4      -1    6      s 
WAVeform     :WAVeform:STARt?                                    wfmdata            4      -1    7      s 
WAVeform     :WAVeform:STOP                                      wfmdata            5      -1    6      s 
WAVeform     :WAVeform:STOP?                                     wfmdata            5      -1    7      s 
WAVeform     :WAVeform:BEGin                                     wfmdata            14     -1    7      s 
WAVeform     :WAVeform:END                                       wfmdata            15     -1    7      s 
WAVeform     :WAVeform:RESet                                     wfmdata            16     -1    7      s 
WAVeform     :WAVeform:PREamble?                                 wfmdata            17     -1    9      s 
WAVeform     :WAVeform:STATus?                                   wfmdata            18     -1    7      s 
```

```
ACQuire      0     SET   0     
ACQuire      1     GET   0     
ACQuire      2     SET   6     AUTO (0), 1k (1), 10k (2), 100k (3), 1M (4), 10M (5), 25M (6), 50M (7), 100M (8), 125M (9), 200M (12), 250M (10), 500M (11), 1000 (1), 10000 (2), 100000 (3), 1000000 (4), 10000000 (5), 25000000 (6), 50000000 (7), 100000000 (8), 125000000 (9), 200000000 (12), 250000000 (10), 500000000 (11), 1e3 (1), 1e4 (2), 1e5 (3), 1e6 (4), 1e7 (5), 2.5e7 (6), 5e7 (7), 1e8 (8), 1.25e8 (9), 2e8 (12), 2.5e8 (10), 5e8 (11)
ACQuire      3     GET   2     
ACQuire      4     GET   15    
ACQuire      5     SET   6     NORMal (0), PEAK (1), AVERages (2), HRESolution (3)
ACQuire      6     GET   6     NORM (0), PEAK (1), AVER (2), HRES (3)
ACQuire      7     SET   3     
ACQuire      8     GET   3     
BUS1         0     SET   6     PARallel (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEXray (6), M1553 (8)
BUS1         1     GET   6     PAR (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEX (6), M1553 (8)
BUS1         2     SET   3     
BUS1         3     GET   3     
BUS1         4     SET   6     HEX (0), ASCii (3), DEC (1), BIN (2)
BUS1         5     GET   6     HEX (0), ASC (3), DEC (1), BIN (2)
BUS1         6     SET   6     HEX (0), DEC (1), BIN (2), ASCii (3)
BUS1         7     GET   6     HEX (0), DEC (1), BIN (2), ASC (3)
BUS1         8     SET   6     PACKets (0), DETails (1), PAYLoad (2)
BUS1         9     GET   6     PACK (0), DET (1), PAYL (2)
BUS1         10    SET   4     
BUS1         11    GET   5     
BUS1         12    SET   0     
BUS1         13    GET   0     
BUS1         14    SET   34    
BUS1         15    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANSub1 (11)
BUS1         16    GET   15    
BUS1         17    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANS1 (11)
BUS1         18    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS1         19    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS1         20    SET   6     POSitive (0), NEGative (1), BOTH (2)
BUS1         21    GET   6     POS (0), NEG (1), BOTH (2)
BUS1         22    SET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS1         23    GET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS1         24    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS1         25    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS1         26    SET   6     NEGative (0), POSitive (1)
BUS1         27    GET   6     NEG (0), POS (1)
BUS1         28    SET   36    
BUS1         29    GET   13    
BUS1         30    SET   6     POSitive (0), NEGative (1)
BUS1         31    GET   6     POS (0), NEG (1)
BUS1         32    SET   6     LSB (0), MSB (1)
BUS1         33    GET   6     LSB (0), MSB (1)
BUS1         34    SET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS1         35    GET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS1         36    SET   6     1 (0), 1.5 (2), 2 (1)
BUS1         37    GET   6     1 (0), 1.5 (2), 2 (1)
BUS1         38    SET   6     NONE (0), ODD (1), EVEN (2)
BUS1         39    GET   6     NONE (0), ODD (1), EVEN (2)
BUS1         40    SET   6     NULL (0), LF (10), CR (13), SP (32)
BUS1         41    GET   6     NULL (0), LF (10), CR (13), SP (32)
BUS1         42    SET   6     NORMal (0), RW (1)
BUS1         43    GET   6     NORM (0), RW (1)
BUS1         44    SET   6     HIGH (1), LOW (0)
BUS1         45    GET   6     HIGH (1), LOW (0)
BUS1         46    SET   6     MSB (1), LSB (0)
BUS1         47    GET   6     MSB (1), LSB (0)
BUS1         48    SET   6     CS (0), TIMeout (1)
BUS1         49    GET   6     CS (0), TIM (1)
BUS1         50    SET   6     TX (3), RX (2), CANH (0), CANL (1), DIFFerential (4)
BUS1         51    GET   6     TX (3), RX (2), CANH (0), CANL (1), DIFF (4)
BUS1         52    SET   6     BP (0), BM (1), RT (2)
BUS1         53    GET   6     BP (0), BM (1), RT (2)
BUS1         54    SET   6     NOPARity (0), PARity (1)
BUS1         55    GET   6     NOP (0), PAR (1)
BUS1         56    SET   6     V1X (0), V2X (1), MIXed (2)
BUS1         57    GET   6     V1X (0), V2X (1), MIX (2)
BUS1         58    SET   6     IIS (0), LJ (1), RJ (2)
BUS1         59    GET   6     IIS (0), LJ (1), RJ (2)
BUS1         60    SET   6     NEGative (1), POSitive (0)
BUS1         61    GET   6     NEG (1), POS (0)
BUS1         62    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
BUS1         63    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
BUS2         0     SET   6     PARallel (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEXray (6), M1553 (8)
BUS2         1     GET   6     PAR (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEX (6), M1553 (8)
BUS2         2     SET   3     
BUS2         3     GET   3     
BUS2         4     SET   6     HEX (0), ASCii (3), DEC (1), BIN (2)
BUS2         5     GET   6     HEX (0), ASC (3), DEC (1), BIN (2)
BUS2         6     SET   6     HEX (0), DEC (1), BIN (2), ASCii (3)
BUS2         7     GET   6     HEX (0), DEC (1), BIN (2), ASC (3)
BUS2         8     SET   6     PACKets (0), DETails (1), PAYLoad (2)
BUS2         9     GET   6     PACK (0), DET (1), PAYL (2)
BUS2         10    SET   4     
BUS2         11    GET   5     
BUS2         12    SET   0     
BUS2         13    GET   0     
BUS2         14    SET   34    
BUS2         15    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANSub1 (11)
BUS2         16    GET   15    
BUS2         17    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANS1 (11)
BUS2         18    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS2         19    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS2         20    SET   6     POSitive (0), NEGative (1), BOTH (2)
BUS2         21    GET   6     POS (0), NEG (1), BOTH (2)
BUS2         22    SET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS2         23    GET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS2         24    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS2         25    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS2         26    SET   6     NEGative (0), POSitive (1)
BUS2         27    GET   6     NEG (0), POS (1)
BUS2         28    SET   36    
BUS2         29    GET   13    
BUS2         30    SET   6     POSitive (0), NEGative (1)
BUS2         31    GET   6     POS (0), NEG (1)
BUS2         32    SET   6     LSB (0), MSB (1)
BUS2         33    GET   6     LSB (0), MSB (1)
BUS2         34    SET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS2         35    GET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS2         36    SET   6     1 (0), 1.5 (2), 2 (1)
BUS2         37    GET   6     1 (0), 1.5 (2), 2 (1)
BUS2         38    SET   6     NONE (0), ODD (1), EVEN (2)
BUS2         39    GET   6     NONE (0), ODD (1), EVEN (2)
BUS2         40    SET   6     NULL (0), LF (10), CR (13), SP (32)
BUS2         41    GET   6     NULL (0), LF (10), CR (13), SP (32)
BUS2         42    SET   6     NORMal (0), RW (1)
BUS2         43    GET   6     NORM (0), RW (1)
BUS2         44    SET   6     HIGH (1), LOW (0)
BUS2         45    GET   6     HIGH (1), LOW (0)
BUS2         46    SET   6     MSB (1), LSB (0)
BUS2         47    GET   6     MSB (1), LSB (0)
BUS2         48    SET   6     CS (0), TIMeout (1)
BUS2         49    GET   6     CS (0), TIM (1)
BUS2         50    SET   6     TX (3), RX (2), CANH (0), CANL (1), DIFFerential (4)
BUS2         51    GET   6     TX (3), RX (2), CANH (0), CANL (1), DIFF (4)
BUS2         52    SET   6     BP (0), BM (1), RT (2)
BUS2         53    GET   6     BP (0), BM (1), RT (2)
BUS2         54    SET   6     NOPARity (0), PARity (1)
BUS2         55    GET   6     NOP (0), PAR (1)
BUS2         56    SET   6     V1X (0), V2X (1), MIXed (2)
BUS2         57    GET   6     V1X (0), V2X (1), MIX (2)
BUS2         58    SET   6     IIS (0), LJ (1), RJ (2)
BUS2         59    GET   6     IIS (0), LJ (1), RJ (2)
BUS2         60    SET   6     NEGative (1), POSitive (0)
BUS2         61    GET   6     NEG (1), POS (0)
BUS2         62    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
BUS2         63    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
BUS3         0     SET   6     PARallel (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEXray (6), M1553 (8)
BUS3         1     GET   6     PAR (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEX (6), M1553 (8)
BUS3         2     SET   3     
BUS3         3     GET   3     
BUS3         4     SET   6     HEX (0), ASCii (3), DEC (1), BIN (2)
BUS3         5     GET   6     HEX (0), ASC (3), DEC (1), BIN (2)
BUS3         6     SET   6     HEX (0), DEC (1), BIN (2), ASCii (3)
BUS3         7     GET   6     HEX (0), DEC (1), BIN (2), ASC (3)
BUS3         8     SET   6     PACKets (0), DETails (1), PAYLoad (2)
BUS3         9     GET   6     PACK (0), DET (1), PAYL (2)
BUS3         10    SET   4     
BUS3         11    GET   5     
BUS3         12    SET   0     
BUS3         13    GET   0     
BUS3         14    SET   34    
BUS3         15    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANSub1 (11)
BUS3         16    GET   15    
BUS3         17    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANS1 (11)
BUS3         18    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS3         19    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS3         20    SET   6     POSitive (0), NEGative (1), BOTH (2)
BUS3         21    GET   6     POS (0), NEG (1), BOTH (2)
BUS3         22    SET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS3         23    GET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS3         24    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS3         25    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS3         26    SET   6     NEGative (0), POSitive (1)
BUS3         27    GET   6     NEG (0), POS (1)
BUS3         28    SET   36    
BUS3         29    GET   13    
BUS3         30    SET   6     POSitive (0), NEGative (1)
BUS3         31    GET   6     POS (0), NEG (1)
BUS3         32    SET   6     LSB (0), MSB (1)
BUS3         33    GET   6     LSB (0), MSB (1)
BUS3         34    SET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS3         35    GET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS3         36    SET   6     1 (0), 1.5 (2), 2 (1)
BUS3         37    GET   6     1 (0), 1.5 (2), 2 (1)
BUS3         38    SET   6     NONE (0), ODD (1), EVEN (2)
BUS3         39    GET   6     NONE (0), ODD (1), EVEN (2)
BUS3         40    SET   6     NULL (0), LF (10), CR (13), SP (32)
BUS3         41    GET   6     NULL (0), LF (10), CR (13), SP (32)
BUS3         42    SET   6     NORMal (0), RW (1)
BUS3         43    GET   6     NORM (0), RW (1)
BUS3         44    SET   6     HIGH (1), LOW (0)
BUS3         45    GET   6     HIGH (1), LOW (0)
BUS3         46    SET   6     MSB (1), LSB (0)
BUS3         47    GET   6     MSB (1), LSB (0)
BUS3         48    SET   6     CS (0), TIMeout (1)
BUS3         49    GET   6     CS (0), TIM (1)
BUS3         50    SET   6     TX (3), RX (2), CANH (0), CANL (1), DIFFerential (4)
BUS3         51    GET   6     TX (3), RX (2), CANH (0), CANL (1), DIFF (4)
BUS3         52    SET   6     BP (0), BM (1), RT (2)
BUS3         53    GET   6     BP (0), BM (1), RT (2)
BUS3         54    SET   6     NOPARity (0), PARity (1)
BUS3         55    GET   6     NOP (0), PAR (1)
BUS3         56    SET   6     V1X (0), V2X (1), MIXed (2)
BUS3         57    GET   6     V1X (0), V2X (1), MIX (2)
BUS3         58    SET   6     IIS (0), LJ (1), RJ (2)
BUS3         59    GET   6     IIS (0), LJ (1), RJ (2)
BUS3         60    SET   6     NEGative (1), POSitive (0)
BUS3         61    GET   6     NEG (1), POS (0)
BUS3         62    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
BUS3         63    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
BUS4         0     SET   6     PARallel (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEXray (6), M1553 (8)
BUS4         1     GET   6     PAR (0), RS232 (1), SPI (2), IIC (3), IIS (7), LIN (4), CAN (5), FLEX (6), M1553 (8)
BUS4         2     SET   3     
BUS4         3     GET   3     
BUS4         4     SET   6     HEX (0), ASCii (3), DEC (1), BIN (2)
BUS4         5     GET   6     HEX (0), ASC (3), DEC (1), BIN (2)
BUS4         6     SET   6     HEX (0), DEC (1), BIN (2), ASCii (3)
BUS4         7     GET   6     HEX (0), DEC (1), BIN (2), ASC (3)
BUS4         8     SET   6     PACKets (0), DETails (1), PAYLoad (2)
BUS4         9     GET   6     PACK (0), DET (1), PAYL (2)
BUS4         10    SET   4     
BUS4         11    GET   5     
BUS4         12    SET   0     
BUS4         13    GET   0     
BUS4         14    SET   34    
BUS4         15    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANSub1 (11)
BUS4         16    GET   15    
BUS4         17    SET   6     PAL (0), TX (1), RX (2), SCL (3), SDA (4), CS (5), CLK (6), MISO (7), MOSI (8), LIN (9), CAN (10), CANS1 (11)
BUS4         18    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS4         19    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), OFF (0)
BUS4         20    SET   6     POSitive (0), NEGative (1), BOTH (2)
BUS4         21    GET   6     POS (0), NEG (1), BOTH (2)
BUS4         22    SET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS4         23    GET   6     CH1 (1), CH2 (2), CH3 (3), CH4 (4), D7D0 (5), D15D8 (6), D15D0 (7), D0D7 (8), D8D15 (9), D0D15 (10), USER (11)
BUS4         24    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS4         25    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
BUS4         26    SET   6     NEGative (0), POSitive (1)
BUS4         27    GET   6     NEG (0), POS (1)
BUS4         28    SET   36    
BUS4         29    GET   13    
BUS4         30    SET   6     POSitive (0), NEGative (1)
BUS4         31    GET   6     POS (0), NEG (1)
BUS4         32    SET   6     LSB (0), MSB (1)
BUS4         33    GET   6     LSB (0), MSB (1)
BUS4         34    SET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS4         35    GET   6     5 (5), 6 (6), 7 (7), 8 (8), 9 (9)
BUS4         36    SET   6     1 (0), 1.5 (2), 2 (1)
BUS4         37    GET   6     1 (0), 1.5 (2), 2 (1)
BUS4         38    SET   6     NONE (0), ODD (1), EVEN (2)
BUS4         39    GET   6     NONE (0), ODD (1), EVEN (2)
BUS4         40    SET   6     NULL (0), LF (10), CR (13), SP (32)
BUS4         41    GET   6     NULL (0), LF (10), CR (13), SP (32)
BUS4         42    SET   6     NORMal (0), RW (1)
BUS4         43    GET   6     NORM (0), RW (1)
BUS4         44    SET   6     HIGH (1), LOW (0)
BUS4         45    GET   6     HIGH (1), LOW (0)
BUS4         46    SET   6     MSB (1), LSB (0)
BUS4         47    GET   6     MSB (1), LSB (0)
BUS4         48    SET   6     CS (0), TIMeout (1)
BUS4         49    GET   6     CS (0), TIM (1)
BUS4         50    SET   6     TX (3), RX (2), CANH (0), CANL (1), DIFFerential (4)
BUS4         51    GET   6     TX (3), RX (2), CANH (0), CANL (1), DIFF (4)
BUS4         52    SET   6     BP (0), BM (1), RT (2)
BUS4         53    GET   6     BP (0), BM (1), RT (2)
BUS4         54    SET   6     NOPARity (0), PARity (1)
BUS4         55    GET   6     NOP (0), PAR (1)
BUS4         56    SET   6     V1X (0), V2X (1), MIXed (2)
BUS4         57    GET   6     V1X (0), V2X (1), MIX (2)
BUS4         58    SET   6     IIS (0), LJ (1), RJ (2)
BUS4         59    GET   6     IIS (0), LJ (1), RJ (2)
BUS4         60    SET   6     NEGative (1), POSitive (0)
BUS4         61    GET   6     NEG (1), POS (0)
BUS4         62    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
BUS4         63    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
CALibration  0     SET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
CALibration  1     GET   0     
CALibration  2     GET   3     
CALibration  3     SET   6     50_X2 (0), 50_X20 (1), 1M_X1 (2), 1M_X7 (3)
CALibration  4     SET   0     
CALibration  5     SET   10    
CALibration  6     GET   10    
CALibration  7     SET   3     
CALibration  8     SET   6     dc (0), lf (1), mfc (2), hf (3)
CALibration  9     SET   6     GGND (0), DDELay (1), MLF (3), CHDelay (2)
CALibration  10    SET   5     
CALibration  11    GET   5     
CALibration  12    GET   4     
CHANnel1     0     SET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel1     1     GET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel1     2     SET   6     DC (0), AC (1)
CHANnel1     3     GET   6     DC (0), AC (1)
CHANnel1     4     SET   3     
CHANnel1     5     GET   3     
CHANnel1     6     SET   10    
CHANnel1     7     GET   10    
CHANnel1     8     SET   6     WATT (1), AMPere (2), VOLTage (3), UNKNown (4)
CHANnel1     9     GET   6     WATT (1), AMP (2), VOLT (3), UNKN (4)
CHANnel1     10    SET   36    
CHANnel1     11    GET   13    
CHANnel1     12    SET   6     OMEG (0), FIFTy (1)
CHANnel1     13    GET   6     OMEG (0), FIFT (1)
CHANnel1     14    SET   34    
CHANnel1     15    GET   15    
CHANnel1     16    SET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel1     17    GET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel1     18    SET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel1     19    GET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel2     0     SET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel2     1     GET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel2     2     SET   6     DC (0), AC (1)
CHANnel2     3     GET   6     DC (0), AC (1)
CHANnel2     4     SET   3     
CHANnel2     5     GET   3     
CHANnel2     6     SET   10    
CHANnel2     7     GET   10    
CHANnel2     8     SET   6     WATT (1), AMPere (2), VOLTage (3), UNKNown (4)
CHANnel2     9     GET   6     WATT (1), AMP (2), VOLT (3), UNKN (4)
CHANnel2     10    SET   36    
CHANnel2     11    GET   13    
CHANnel2     12    SET   6     OMEG (0), FIFTy (1)
CHANnel2     13    GET   6     OMEG (0), FIFT (1)
CHANnel2     14    SET   34    
CHANnel2     15    GET   15    
CHANnel2     16    SET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel2     17    GET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel2     18    SET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel2     19    GET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel3     0     SET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel3     1     GET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel3     2     SET   6     DC (0), AC (1)
CHANnel3     3     GET   6     DC (0), AC (1)
CHANnel3     4     SET   3     
CHANnel3     5     GET   3     
CHANnel3     6     SET   10    
CHANnel3     7     GET   10    
CHANnel3     8     SET   6     WATT (1), AMPere (2), VOLTage (3), UNKNown (4)
CHANnel3     9     GET   6     WATT (1), AMP (2), VOLT (3), UNKN (4)
CHANnel3     10    SET   36    
CHANnel3     11    GET   13    
CHANnel3     12    SET   6     OMEG (0), FIFTy (1)
CHANnel3     13    GET   6     OMEG (0), FIFT (1)
CHANnel3     14    SET   34    
CHANnel3     15    GET   15    
CHANnel3     16    SET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel3     17    GET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel3     18    SET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel3     19    GET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel4     0     SET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel4     1     GET   6     OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
CHANnel4     2     SET   6     DC (0), AC (1)
CHANnel4     3     GET   6     DC (0), AC (1)
CHANnel4     4     SET   3     
CHANnel4     5     GET   3     
CHANnel4     6     SET   10    
CHANnel4     7     GET   10    
CHANnel4     8     SET   6     WATT (1), AMPere (2), VOLTage (3), UNKNown (4)
CHANnel4     9     GET   6     WATT (1), AMP (2), VOLT (3), UNKN (4)
CHANnel4     10    SET   36    
CHANnel4     11    GET   13    
CHANnel4     12    SET   6     OMEG (0), FIFTy (1)
CHANnel4     13    GET   6     OMEG (0), FIFT (1)
CHANnel4     14    SET   34    
CHANnel4     15    GET   15    
CHANnel4     16    SET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel4     17    GET   6     0.01 (0), 0.02 (1), 0.05 (2), 0.1 (3), 0.2 (4), 0.5 (5), 1 (6), 2 (7), 5 (8), 10 (9), 20 (10), 50 (11), 100 (12), 200 (13), 500 (14), 1000 (15), 2000 (16), 5000 (17), 10000 (18), 20000 (19), 50000 (20)
CHANnel4     18    SET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
CHANnel4     19    GET   6     BNC (0), RP1 (1), TP1 (128), KP1 (256), LP1 (512)
COMMon       0     SET   0     
COMMon       1     GET   0     
COMMon       2     GET   4     
COMMon       3     GET   3     
COMMon       4     GET   255   
COUNter      0     GET   4     
COUNter      1     SET   3     
COUNter      2     GET   3     
COUNter      3     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), EXT (22)
COUNter      4     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), EXT (22)
COUNter      5     SET   6     FREQuency (1), PERiod (2), TOTalize (3)
COUNter      6     GET   6     FREQ (1), PER (2), TOT (3)
COUNter      7     SET   0     
COUNter      8     GET   0     
CURSor       0     SET   6     OFF (0), MANual (1), TRACk (2), XY (4)
CURSor       1     GET   6     OFF (0), MAN (1), TRAC (2), XY (4)
CURSor       2     SET   6     TIME (0), AMPLitude (1)
CURSor       3     GET   6     TIME (0), AMPL (1)
CURSor       4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), LA (79), NONE (0)
CURSor       5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), LA (79), NONE (0)
CURSor       6     SET   6     SECond (5), HZ (6), PERCent (8), DEGRee (7)
CURSor       7     GET   6     SEC (5), HZ (6), PERC (8), DEGR (7)
CURSor       8     SET   6     SOURce (2), PERCent (8)
CURSor       9     GET   6     SOUR (2), PERC (8)
CURSor       10    SET   0     
CURSor       11    GET   0     
CURSor       12    GET   80    
CURSor       13    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), NONE (0)
CURSor       14    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), NONE (0)
DISPlay      0     SET   6     VECTors (0), DOTS (1)
DISPlay      1     GET   6     VECT (0), DOTS (1)
DISPlay      2     SET   6     MIN (0), 0.1 (1), 0.2 (2), 0.5 (3), 1 (4), 2 (5), 5 (6), 10 (7), INFinite (8)
DISPlay      3     GET   6     MIN (0), 0.1 (1), 0.2 (2), 0.5 (3), 1 (4), 2 (5), 5 (6), 10 (7), INF (8)
DISPlay      4     SET   0     
DISPlay      5     GET   0     
DISPlay      6     SET   6     FULL (0), HALF (1), NONE (2), IRE (3)
DISPlay      7     GET   6     FULL (0), HALF (1), NONE (2), IRE (3)
DISPlay      8     GET   83    
DISPlay      9     SET   6     BMP (1), PNG (0), JPG (2), TIFF (3)
DISPlay      10    GET   85    
DISPlay      11    SET   6     PNG (0), JPG (2), TIFF (3)
DISPlay      12    SET   3     
DISPlay      13    GET   3     
DVM          0     GET   15    
DVM          1     SET   3     
DVM          2     GET   3     
DVM          3     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
DVM          4     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
DVM          5     SET   6     ACRMs (0), DC (1), DCRMs (2)
DVM          6     GET   6     ACRM (0), DC (1), DCRM (2)
HISTogram    0     SET   3     
HISTogram    1     GET   3     
HISTogram    2     SET   6     HORizontal (0), VERTical (1), MEAS (2), JITMeas (3)
HISTogram    3     GET   6     HOR (0), VERT (1), MEAS (2), JITM (3)
HISTogram    4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), OFF (0)
HISTogram    5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), OFF (0)
HISTogram    6     SET   0     
HISTogram    7     GET   0     
HISTogram    8     SET   34    
HISTogram    9     GET   15    
HISTogram    10    SET   36    
HISTogram    11    GET   13    
JITTer       0     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
JITTer       1     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
JITTer       2     SET   3     
JITTer       3     GET   3     
LA           0     SET   3     
LA           1     GET   3     
LA           2     SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), NONE (0)
LA           3     GET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), NONE (0)
LA           4     SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), GROup1 (1), GROup2 (2), GROup3 (3), GROup4 (4), POD1 (24), POD2 (25)
LA           5     SET   6     0 (0), 1 (1)
LA           6     SET   6     GROup1 (129), GROup2 (130), GROup3 (131), GROup4 (132)
LA           7     SET   6     SMALl (0), LARGe (2), MEDium (1)
LA           8     GET   6     SMAL (0), LARG (2), MED (1)
LA           9     SET   36    
LA           10    GET   13    
LA           11    SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
LA           12    SET   0     
LA           13    GET   0     
LA           14    SET   4     
LA           15    GET   4     
LA           16    SET   34    
LA           17    GET   15    
LA           18    SET   6     GROup1 (1), GROup2 (2), GROup3 (3), GROup4 (4)
LAN          0     SET   3     
LAN          1     GET   3     
LAN          2     SET   4     
LAN          3     GET   4     
LAN          4     GET   6     UNLINK (0), CONNECTED (1), INIT (2), UNBOUND (3), IPCONFLICT (4), BUSY (5), CONFIGURED (6), DHCPFAILED (7), INVALIDIP (8), IPLOSE (9), SETMAC (10)
LAN          5     SET   6     USB (0), LXI (1), SOCKET (2)
LAN          6     SET   0     
MASK         0     SET   3     
MASK         1     GET   3     
MASK         2     SET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MASK         3     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MASK         4     SET   6     RUN (1), STOP (0)
MASK         5     GET   6     RUN (1), STOP (0)
MASK         6     SET   32    
MASK         7     GET   17    
MASK         8     SET   6     FAIL (0), PASS (1), TOTal (2)
MASK         9     GET   0     
MASK         10    SET   0     
MATH1        0     SET   3     
MATH1        1     GET   3     
MATH1        2     SET   6     ADD (0), SUBTract (1), MULTiply (2), DIVision (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPASs (16), HPASs (17), BPASs (18), BSTOp (19), AXB (20)
MATH1        3     GET   6     ADD (0), SUBT (1), MULT (2), DIV (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPAS (16), HPAS (17), BPAS (18), BST (19), AXB (20)
MATH1        4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36)
MATH1        5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36)
MATH1        6     SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH1        7     GET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH1        8     SET   35    
MATH1        9     GET   14    
MATH1        10    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH1        11    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH1        12    SET   6     RECTangle (0), BLACkman (1), HANNing (2), HAMMing (3), FLATtop (4), TRIangle (5)
MATH1        13    GET   6     RECT (0), BLAC (1), HANN (2), HAMM (3), FLAT (4), TRI (5)
MATH1        14    SET   6     VRMS (0), DB (1)
MATH1        15    GET   6     VRMS (0), DB (1)
MATH1        16    SET   34    
MATH1        17    GET   15    
MATH1        18    SET   0     
MATH1        19    GET   0     
MATH1        20    SET   6     AMPorder (0), FREQorder (1)
MATH1        21    GET   6     AMP (0), FREQ (1)
MATH1        22    GET   81    
MATH1        23    SET   6     LPASs (16), HPASs (17), BPASs (18), BSTop (19)
MATH1        24    GET   6     LPAS (16), HPAS (17), BPAS (18), BST (19)
MATH1        25    SET   31    
MATH1        26    GET   18    
MATH2        0     SET   3     
MATH2        1     GET   3     
MATH2        2     SET   6     ADD (0), SUBTract (1), MULTiply (2), DIVision (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPASs (16), HPASs (17), BPASs (18), BSTOp (19), AXB (20)
MATH2        3     GET   6     ADD (0), SUBT (1), MULT (2), DIV (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPAS (16), HPAS (17), BPAS (18), BST (19), AXB (20)
MATH2        4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36), MATH1 (37)
MATH2        5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36), MATH1 (37)
MATH2        6     SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH2        7     GET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH2        8     SET   35    
MATH2        9     GET   14    
MATH2        10    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH2        11    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH2        12    SET   6     RECTangle (0), BLACkman (1), HANNing (2), HAMMing (3), FLATtop (4), TRIangle (5)
MATH2        13    GET   6     RECT (0), BLAC (1), HANN (2), HAMM (3), FLAT (4), TRI (5)
MATH2        14    SET   6     VRMS (0), DB (1)
MATH2        15    GET   6     VRMS (0), DB (1)
MATH2        16    SET   34    
MATH2        17    GET   15    
MATH2        18    SET   0     
MATH2        19    GET   0     
MATH2        20    SET   6     AMPorder (0), FREQorder (1)
MATH2        21    GET   6     AMP (0), FREQ (1)
MATH2        22    GET   81    
MATH2        23    SET   6     LPASs (16), HPASs (17), BPASs (18), BSTop (19)
MATH2        24    GET   6     LPAS (16), HPAS (17), BPAS (18), BST (19)
MATH2        25    SET   31    
MATH2        26    GET   18    
MATH3        0     SET   3     
MATH3        1     GET   3     
MATH3        2     SET   6     ADD (0), SUBTract (1), MULTiply (2), DIVision (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPASs (16), HPASs (17), BPASs (18), BSTOp (19), AXB (20)
MATH3        3     GET   6     ADD (0), SUBT (1), MULT (2), DIV (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPAS (16), HPAS (17), BPAS (18), BST (19), AXB (20)
MATH3        4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36), MATH1 (37), MATH2 (38)
MATH3        5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36), MATH1 (37), MATH2 (38)
MATH3        6     SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH3        7     GET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH3        8     SET   35    
MATH3        9     GET   14    
MATH3        10    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH3        11    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH3        12    SET   6     RECTangle (0), BLACkman (1), HANNing (2), HAMMing (3), FLATtop (4), TRIangle (5)
MATH3        13    GET   6     RECT (0), BLAC (1), HANN (2), HAMM (3), FLAT (4), TRI (5)
MATH3        14    SET   6     VRMS (0), DB (1)
MATH3        15    GET   6     VRMS (0), DB (1)
MATH3        16    SET   34    
MATH3        17    GET   15    
MATH3        18    SET   0     
MATH3        19    GET   0     
MATH3        20    SET   6     AMPorder (0), FREQorder (1)
MATH3        21    GET   6     AMP (0), FREQ (1)
MATH3        22    GET   81    
MATH3        23    SET   6     LPASs (16), HPASs (17), BPASs (18), BSTop (19)
MATH3        24    GET   6     LPAS (16), HPAS (17), BPAS (18), BST (19)
MATH3        25    SET   31    
MATH3        26    GET   18    
MATH4        0     SET   3     
MATH4        1     GET   3     
MATH4        2     SET   6     ADD (0), SUBTract (1), MULTiply (2), DIVision (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPASs (16), HPASs (17), BPASs (18), BSTOp (19), AXB (20)
MATH4        3     GET   6     ADD (0), SUBT (1), MULT (2), DIV (3), AND (4), OR (5), XOR (6), NOT (7), FFT (8), INTG (9), DIFF (10), SQRT (11), LOG (12), LN (13), EXP (14), ABS (15), LPAS (16), HPAS (17), BPAS (18), BST (19), AXB (20)
MATH4        4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36), MATH1 (37), MATH2 (38), MATH3 (39)
MATH4        5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), REF1 (27), REF2 (28), REF3 (29), REF4 (30), REF5 (31), REF6 (32), REF7 (33), REF8 (34), REF9 (35), REF10 (36), MATH1 (37), MATH2 (38), MATH3 (39)
MATH4        6     SET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH4        7     GET   6     D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH4        8     SET   35    
MATH4        9     GET   14    
MATH4        10    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MATH4        11    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MATH4        12    SET   6     RECTangle (0), BLACkman (1), HANNing (2), HAMMing (3), FLATtop (4), TRIangle (5)
MATH4        13    GET   6     RECT (0), BLAC (1), HANN (2), HAMM (3), FLAT (4), TRI (5)
MATH4        14    SET   6     VRMS (0), DB (1)
MATH4        15    GET   6     VRMS (0), DB (1)
MATH4        16    SET   34    
MATH4        17    GET   15    
MATH4        18    SET   0     
MATH4        19    GET   0     
MATH4        20    SET   6     AMPorder (0), FREQorder (1)
MATH4        21    GET   6     AMP (0), FREQ (1)
MATH4        22    GET   81    
MATH4        23    SET   6     LPASs (16), HPASs (17), BPASs (18), BSTop (19)
MATH4        24    GET   6     LPAS (16), HPAS (17), BPAS (18), BST (19)
MATH4        25    SET   31    
MATH4        26    GET   18    
MEASure      0     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40)
MEASure      1     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40)
MEASure      2     SET   3     
MEASure      3     GET   3     
MEASure      4     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), EXT (22)
MEASure      5     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), EXT (22)
MEASure      6     GET   4     
MEASure      7     SET   6     ITEM1 (0), ITEM2 (1), ITEM3 (2), ITEM4 (3), ITEM5 (4), ITEM6 (5), ITEM7 (6), ITEM8 (7), ITEM9 (8), ITEM10 (9), ALL (10)
MEASure      8     SET   6     OFF (0), CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
MEASure      9     GET   6     OFF (0), CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
MEASure      10    SET   6     VMAX (30), VMIN (31), VPP (32), VTOP (33), VBASe (34), VAMP (35), VAVG (39), VRMS (40), OVERshoot (42), PREShoot (43), MARea (44), MPARea (45), PERiod (0), FREQuency (1), RTIMe (2), FTIMe (3), PWIDth (4), NWIDth (5), PDUTy (6), NDUTy (7), TVMax (12), TVMin (13), PSLewrate (14), NSLewrate (15), VUPPer (36), VMID (37), VLOWer (38), VARiance (46), PVRMs (41), PPULses (8), NPULses (9), PEDGes (10), NEDGes (11), RRDelay (20), RFDelay (21), FRDelay (22), FFDelay (23), RRPHase (24), RFPHase (25), FRPHase (26), FFPHase (27)
MEASure      11    GET   84    
MEASure      12    SET   6     MAXimum (0), MINimum (1), CURRent (2), AVERages (3), SDEViation (4)
MEASure      13    SET   7     
MEASure      14    GET   0     
MEASure      15    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40)
MEASure      16    SET   6     NORMal (0), PRECision (1)
MEASure      17    GET   6     NORM (0), PREC (1)
MEASure      18    SET   6     MAIN (0), ZOOM (1), CURSor (2)
MEASure      19    GET   6     MAIN (0), ZOOM (1), CURS (2)
MEASure      20    SET   6     THReshold (1), RANGe (2), AMPMethod (3)
MEASure      21    GET   6     THR (1), RANG (2), AMPM (3)
MEASure      22    SET   0     
MEASure      23    GET   2     
POWer        0     SET   6     QUALity (0), RIPPle (1)
POWer        1     GET   6     QUAL (0), RIPP (1)
POWer        2     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
POWer        3     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
POWer        4     SET   6     ABSolute (1), PERCent (0)
POWer        5     GET   6     ABS (1), PERC (0)
POWer        6     SET   34    
POWer        7     GET   15    
POWer        8     SET   0     
POWer        9     GET   0     
POWer        10    SET   3     
POWer        11    GET   3     
POWer        12    SET   6     VOLTage (0), CURRent (1)
POWer        13    GET   6     VOLT (0), CURR (1)
QUICk        0     SET   6     SIMage (0), SWAVe (1), SSETup (2), AMEasure (6), SRESet (7)
QUICk        1     GET   6     SIM (0), SWAV (1), SSET (2), AME (6), SRES (7)
RECord       0     SET   3     
RECord       1     GET   3     
RECord       2     SET   0     
RECord       3     GET   0     
REF          0     SET   3     
REF          1     GET   3     
REF          2     SET   0     
REF          3     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
REF          4     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
REF          5     SET   34    
REF          6     GET   15    
REF          7     SET   6     GRAY (0), GREEn (1), BLUe (2), RED (3), ORANge (4)
REF          8     GET   6     GRAY (0), GREE (1), BLUE (2), RED (3), ORAN (4)
REF          9     SET   4     
REF          10    GET   4     
SAVE         0     SET   4     
SAVE         1     SET   3     
SAVE         2     GET   3     
SAVE         3     SET   6     DISPlay (0), MAXimum (1)
SAVE         4     GET   6     DISP (0), MAX (1)
SAVE         5     SET   6     TRACe (1), WAVeform (2), SETup (3), PICTure (4), CSV (5)
SAVE         6     GET   6     TRAC (1), WAV (2), SET (3), PICT (4), CSV (5)
SAVE         7     SET   6     BMP24 (1), PNG (0), JPEG (2), TIFF (3)
SAVE         8     GET   6     BMP24 (1), PNG (0), JPEG (2), TIFF (3)
SAVE         9     SET   6     COLor (0), GRAY (1)
SAVE         10    GET   6     COL (0), GRAY (1)
SAVE         11    GET   0     
SEARch       0     SET   3     
SEARch       1     GET   3     
SEARch       2     SET   6     EDGE (0), PULSe (1), RUNT (2), SLOPe (3)
SEARch       3     GET   6     EDGE (0), PULS (1), RUNT (2), SLOP (3)
SEARch       4     SET   0     
SEARch       5     GET   0     
SEARch       6     GET   13    
SEARch       7     SET   6     NEGative (1), POSitive (0), EITHer (3)
SEARch       8     GET   6     NEG (1), POS (0), EITH (3)
SEARch       9     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
SEARch       10    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
SEARch       11    SET   34    
SEARch       12    GET   15    
SEARch       13    SET   6     POSitive (0), NEGative (1)
SEARch       14    GET   6     POS (0), NEG (1)
SEARch       15    SET   6     NONE (0), GREater (1), LESS (2), GLESs (3)
SEARch       16    GET   6     NONE (0), GRE (1), LESS (2), GLES (3)
SEARch       17    SET   36    
SEARch       18    SET   6     GREater (1), LESS (2), GLESs (3)
SEARch       19    GET   6     GRE (1), LESS (2), GLES (3)
SOURce       0     SET   34    
SOURce       1     GET   15    
SOURce       2     SET   31    
SOURce       3     GET   18    
SOURce       4     SET   6     SINusoid (0), SQUare (1), RAMP (2), PULSe (3), NOISe (5), DC (4), SINC (6), EXPRise (7), EXPFall (8), ECG (9), GAUSs (10), LORentz (11), HAVersine (12), ARBitrary (13)
SOURce       5     GET   6     SIN (0), SQU (1), RAMP (2), PULS (3), NOIS (5), DC (4), SINC (6), EXPR (7), EXPF (8), ECG (9), GAUS (10), LOR (11), HAV (12), ARB (13)
SOURce       6     SET   6     AM (0), FM (1), FSK (2)
SOURce       7     GET   6     AM (0), FM (1), FSK (2)
SOURce       8     SET   0     
SOURce       9     GET   0     
SOURce       10    SET   6     SINusoid (0), SQUare (1), RAMP (2), NOISe (3)
SOURce       11    GET   6     SIN (0), SQU (1), RAMP (2), NOIS (3)
SOURce       12    SET   6     LINear (0), LOG (1), STEP (2)
SOURce       13    GET   6     LIN (0), LOG (1), STEP (2)
SOURce       14    SET   36    
SOURce       15    GET   13    
SOURce       16    SET   6     NCYCle (0), INFinite (1)
SOURce       17    GET   6     NCYC (0), INF (1)
SOURce       18    GET   6     SIN (0), SQU (1), RAMP (2), PULS (3), DC (4), NOIS (5), USER (13)
SOURce       19    GET   4     
SOURce       20    SET   3     
SOURce       21    GET   3     
SOURce       22    SET   6     OMEG (0), FIFTy (1)
SOURce       23    GET   6     OMEG (0), FIFT (1)
SOURce1      0     SET   34    
SOURce1      1     GET   15    
SOURce1      2     SET   31    
SOURce1      3     GET   18    
SOURce1      4     SET   6     SINusoid (0), SQUare (1), RAMP (2), PULSe (3), NOISe (5), DC (4), SINC (6), EXPRise (7), EXPFall (8), ECG (9), GAUSs (10), LORentz (11), HAVersine (12), ARBitrary (13)
SOURce1      5     GET   6     SIN (0), SQU (1), RAMP (2), PULS (3), NOIS (5), DC (4), SINC (6), EXPR (7), EXPF (8), ECG (9), GAUS (10), LOR (11), HAV (12), ARB (13)
SOURce1      6     SET   6     AM (0), FM (1), FSK (2)
SOURce1      7     GET   6     AM (0), FM (1), FSK (2)
SOURce1      8     SET   0     
SOURce1      9     GET   0     
SOURce1      10    SET   6     SINusoid (0), SQUare (1), RAMP (2), NOISe (3)
SOURce1      11    GET   6     SIN (0), SQU (1), RAMP (2), NOIS (3)
SOURce1      12    SET   6     LINear (0), LOG (1), STEP (2)
SOURce1      13    GET   6     LIN (0), LOG (1), STEP (2)
SOURce1      14    SET   36    
SOURce1      15    GET   13    
SOURce1      16    SET   6     NCYCle (0), INFinite (1)
SOURce1      17    GET   6     NCYC (0), INF (1)
SOURce1      18    GET   6     SIN (0), SQU (1), RAMP (2), PULS (3), DC (4), NOIS (5), USER (13)
SOURce1      19    GET   4     
SOURce1      20    SET   3     
SOURce1      21    GET   3     
SOURce1      22    SET   6     OMEG (0), FIFTy (1)
SOURce1      23    GET   6     OMEG (0), FIFT (1)
SOURce2      0     SET   34    
SOURce2      1     GET   15    
SOURce2      2     SET   31    
SOURce2      3     GET   18    
SOURce2      4     SET   6     SINusoid (0), SQUare (1), RAMP (2), PULSe (3), NOISe (5), DC (4), SINC (6), EXPRise (7), EXPFall (8), ECG (9), GAUSs (10), LORentz (11), HAVersine (12), ARBitrary (13)
SOURce2      5     GET   6     SIN (0), SQU (1), RAMP (2), PULS (3), NOIS (5), DC (4), SINC (6), EXPR (7), EXPF (8), ECG (9), GAUS (10), LOR (11), HAV (12), ARB (13)
SOURce2      6     SET   6     AM (0), FM (1), FSK (2)
SOURce2      7     GET   6     AM (0), FM (1), FSK (2)
SOURce2      8     SET   0     
SOURce2      9     GET   0     
SOURce2      10    SET   6     SINusoid (0), SQUare (1), RAMP (2), NOISe (3)
SOURce2      11    GET   6     SIN (0), SQU (1), RAMP (2), NOIS (3)
SOURce2      12    SET   6     LINear (0), LOG (1), STEP (2)
SOURce2      13    GET   6     LIN (0), LOG (1), STEP (2)
SOURce2      14    SET   36    
SOURce2      15    GET   13    
SOURce2      16    SET   6     NCYCle (0), INFinite (1)
SOURce2      17    GET   6     NCYC (0), INF (1)
SOURce2      18    GET   6     SIN (0), SQU (1), RAMP (2), PULS (3), DC (4), NOIS (5), USER (13)
SOURce2      19    GET   4     
SOURce2      20    SET   3     
SOURce2      21    GET   3     
SOURce2      22    SET   6     OMEG (0), FIFTy (1)
SOURce2      23    GET   6     OMEG (0), FIFT (1)
SYSTem       0     SET   6     TOUT (0), PFAil (1)
SYSTem       1     GET   6     TOUT (0), PFA (1)
SYSTem       2     SET   3     
SYSTem       3     GET   3     
SYSTem       4     SET   0     
SYSTem       5     GET   0     
SYSTem       6     SET   6     CH1 (0), CH2 (1), CH3 (2), CH4 (3), MATH (4), REF (5), LA (6), DECode (7), MOFF (8), F1 (9), F2 (10), F3 (11), F4 (12), F5 (13), F6 (14), F7 (15), NPRevious (16), NNEXt (17), NSTop (18), VOFFset1 (19), VOFFset2 (20), VOFFset3 (21), VOFFset4 (22), VSCale1 (23), VSCale2 (24), VSCale3 (25), VSCale4 (26), HSCale (27), HPOSition (28), KFUNction (29), TLEVel (30), TMENu (31), TMODe (32), DEFault (53), CLEar (34), AUTO (35), RSTop (36), SINGle (37), QUICk (38), MEASure (39), ACQuire (40), STORage (41), CURSor (42), DISPlay (43), UTILity (44), FORCe (33), GENerator1 (45), GENerator2 (46), BACK (47), TOUCh (48), ZOOM (49), SEARch (50), WSCale (51), WPOSition (52)
SYSTem       7     SET   6     VOFFset1 (19), VOFFset2 (20), VOFFset3 (21), VOFFset4 (22), VSCale1 (23), VSCale2 (24), VSCale3 (25), VSCale4 (26), HSCale (27), HPOSition (28), KFUNction (29), TLEVel (30), WVOLt (51), WPOSition (52)
SYSTem       8     SET   6     SCHinese (1), TCHinese (2), KORean (6), JAPanese (7), ENGLish (0), GERMan (4), PORTuguese (3), POLish (5), FRENch (8), RUSSian (9), SPAN (10)
SYSTem       9     GET   6     SCH (1), TCH (2), KOR (6), JAP (7), ENGL (0), GERM (4), PORT (3), POL (5), FREN (8), RUSS (9), SPAN (10)
SYSTem       10    SET   4     
SYSTem       11    SET   6     BW071 (26), BW072 (27), BW073 (28), BW12 (0), BW13 (1), BW15 (2), BW23 (3), BW25 (4), BW35 (5), BW610 (31), BW620 (32), BW1020 (33), MSO (6), RL2 (7), RL5 (8), BND (9), COMP (10), EMBD (11), AUTO (12), AUDio (14), SENSor (15), AERO (16), ARINc (17), AWG (18), JITTer (19), MASK (20), PWR (21), DVM (22), CTR (23), EDK (24), 4CH (25)
SYSTem       12    GET   4     
SYSTem       13    SET   5     
SYSTem       14    SET   6     DEFault (0), LATest (1)
SYSTem       15    GET   6     DEF (0), LAT (1)
SYSTem       16    SET   6     DEFault (0), OPEN (1)
SYSTem       17    GET   6     DEF (0), OPEN (1)
SYSTem       18    GET   2     
SYSTem       19    SET   6     FULL (0), OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 750M (14), 1000M (15), 2000M (16), 4000M (17), 1G (15), 2G (16), 4G (17), 5G (18), 10G (19), 20G (20)
SYSTem       20    GET   6     FULL (0), OFF (1), 20M (2), 25M (3), 50M (4), 70M (5), 100M (6), 150M (7), 200M (8), 250M (9), 300M (10), 350M (11), 500M (12), 600M (13), 750M (14), 1000M (15), 2000M (16), 4000M (17), 5G (18), 10G (19), 20G (20)
SYSTem       21    SET   6     OFF (1), COUTput (3), CINPut (0)
SYSTem       22    GET   6     OFF (1), COUTput (3), CINPut (0)
SYSTem       23    SET   6     1 (1), 2 (2), 4 (4), 6 (6), 8 (8), 10 (10), 11 (11), 12 (12), 13 (13), 14 (14), 15 (15), 16 (16), 17 (17)
SYSTem       24    GET   5     
TIMebase     0     SET   3     
TIMebase     1     GET   3     
TIMebase     2     SET   36    
TIMebase     3     GET   13    
TIMebase     4     SET   6     MAIN (0), XY (1), ROLL (2)
TIMebase     5     GET   6     MAIN (0), XY (1), ROLL (2)
TIMebase     6     SET   6     CENTer (0), LB (1), RB (2), TRIG (3), USER (4)
TIMebase     7     GET   6     CENT (0), LB (1), RB (2), TRIG (3), USER (4)
TIMebase     8     SET   0     
TIMebase     9     GET   0     
TIMebase     10    SET   6     STOP (0), RUN (1), SINGle (2)
TRIGger      0     SET   6     EDGE (0), PULSe (1), SLOPe (2), VIDeo (3), PATTern (4), DURation (5), TIMeout (6), RUNT (7), WINDow (8), DELay (10), SETup (11), NEDGe (12), RS232 (13), IIC (14), SPI (15), CAN (16), FLEXray (18), LIN (19), IIS (20), M1553 (22)
TRIGger      1     GET   6     EDGE (0), PULS (1), SLOP (2), VID (3), PATT (4), DUR (5), TIM (6), RUNT (7), WIND (8), DEL (10), SET (11), NEDG (12), RS232 (13), IIC (14), SPI (15), CAN (16), FLEX (18), LIN (19), IIS (20), M1553 (22)
TRIGger      2     SET   6     AC (1), DC (0), LFReject (3), HFReject (4)
TRIGger      3     GET   6     AC (1), DC (0), LFR (3), HFR (4)
TRIGger      4     GET   6     TD (4), WAIT (3), RUN (1), AUTO (2), STOP (0)
TRIGger      5     SET   6     AUTO (0), NORMal (1), SINGle (2)
TRIGger      6     GET   6     AUTO (0), NORM (1), SING (2)
TRIGger      7     SET   36    
TRIGger      8     GET   13    
TRIGger      9     SET   3     
TRIGger      10    GET   3     
TRIGger      11    GET   2     
TRIGger      12    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), ACLine (21), EXT (22)
TRIGger      13    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), ACL (21), EXT (22)
TRIGger      14    SET   6     POSitive (0), NEGative (1), RFALl (3)
TRIGger      15    GET   6     POS (0), NEG (1), RFAL (3)
TRIGger      16    SET   34    
TRIGger      17    GET   15    
TRIGger      18    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
TRIGger      19    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
TRIGger      20    SET   6     GREater (1), LESS (2), GLESs (3)
TRIGger      21    GET   6     GRE (1), LESS (2), GLES (3)
TRIGger      22    SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4)
TRIGger      23    GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4)
TRIGger      24    SET   6     TA (0), TB (1), TAB (2)
TRIGger      25    GET   6     TA (0), TB (1), TAB (2)
TRIGger      26    SET   6     POSitive (0), NEGative (1)
TRIGger      27    GET   6     POS (0), NEG (1)
TRIGger      28    SET   6     ODDField (2), EVENfield (3), LINE (1), ALINes (0)
TRIGger      29    GET   6     ODDF (2), EVEN (3), LINE (1), ALIN (0)
TRIGger      30    SET   0     
TRIGger      31    GET   0     
TRIGger      32    SET   6     PALSecam (1), NTSC (0), 480P (2), 576P (3)
TRIGger      33    GET   6     PALS (1), NTSC (0), 480P (2), 576P (3)
TRIGger      34    SET   6     H (0), L (1), X (2), R (3), F (4)
TRIGger      35    GET   4     
TRIGger      36    SET   6     H (0), L (1), X (2)
TRIGger      37    SET   6     GREater (1), LESS (2), GLESs (3), UNGLess (4)
TRIGger      38    GET   6     GRE (1), LESS (2), GLES (3), UNGL (4)
TRIGger      39    SET   6     NONE (0), GREater (1), LESS (2), GLESs (3)
TRIGger      40    GET   6     NONE (0), GRE (1), LESS (2), GLES (3)
TRIGger      41    SET   6     POSitive (0), NEGative (1), RFALl (2)
TRIGger      42    GET   6     POS (0), NEG (1), RFAL (2)
TRIGger      43    SET   6     ENTer (0), EXIT (1), TIME (2)
TRIGger      44    GET   6     ENT (0), EXIT (1), TIME (2)
TRIGger      45    SET   6     GREater (1), LESS (2), GLESs (3), GOUT (4)
TRIGger      46    GET   6     GRE (1), LESS (2), GLES (3), GOUT (4)
TRIGger      47    SET   6     H (0), L (1)
TRIGger      48    GET   6     H (0), L (1)
TRIGger      49    SET   6     SETup (0), HOLD (1), SETHold (2)
TRIGger      50    GET   6     SET (0), HOLD (1), SETH (2)
TRIGger      51    SET   6     STARt (0), ERRor (1), CERRor (2), DATA (3)
TRIGger      52    GET   6     STAR (0), ERR (1), CERR (2), DATA (3)
TRIGger      53    SET   6     EVEN (2), ODD (1), NONE (0)
TRIGger      54    GET   6     EVEN (2), ODD (1), NONE (0)
TRIGger      55    SET   6     1 (0), 2 (1), 1.5 (2)
TRIGger      56    GET   6     1 (0), 2 (1), 1.5 (2)
TRIGger      57    SET   6     5 (4), 6 (5), 7 (6), 8 (7)
TRIGger      58    GET   6     5 (4), 6 (5), 7 (6), 8 (7)
TRIGger      59    SET   6     STARt (0), STOP (1), RESTart (2), NACKnowledge (3), ADDRess (4), DATA (5), ADATa (6)
TRIGger      60    GET   6     STAR (0), STOP (1), REST (2), NACK (3), ADDR (4), DATA (5), ADAT (6)
TRIGger      61    SET   6     7 (0), 8 (2), 10 (1)
TRIGger      62    GET   6     7 (0), 8 (2), 10 (1)
TRIGger      63    SET   6     READ (1), WRITe (0), RWRite (2)
TRIGger      64    GET   6     READ (1), WRIT (0), RWR (2)
TRIGger      65    SET   7     
TRIGger      66    SET   6     H (0), L (1), RXTX (2), DIFFerential (3)
TRIGger      67    GET   6     H (0), L (1), RXTX (2), DIFF (3)
TRIGger      68    SET   6     SOF (0), EOF (1), IDRemote (2), OVERload (3), IDFRame (4), DATafream (5), IDData (6), ERFReam (7), ERANswer (9), ERCHeck (10), ERFormat (11), ERRandom (12)
TRIGger      69    GET   6     SOF (0), EOF (1), IDR (2), OVER (3), IDFR (4), DAT (5), IDD (6), ERFR (7), ERAN (9), ERCH (10), ERF (11), ERR (12)
TRIGger      70    SET   6     HIGH (0), LOW (1)
TRIGger      71    GET   6     HIGH (0), LOW (1)
TRIGger      72    SET   6     CS (0), TIMeout (1)
TRIGger      73    GET   6     CS (0), TIM (1)
TRIGger      74    SET   6     TSS (0), FRAMe (1), SYMBol (2), ERRor (3)
TRIGger      75    GET   6     TSS (0), FRAM (1), SYMB (2), ERR (3)
TRIGger      76    SET   6     IIS (0), LJ (1), RJ (2)
TRIGger      77    GET   6     IIS (0), LJ (1), RJ (2)
TRIGger      78    SET   6     NEGative (1), POSitive (0)
TRIGger      79    GET   6     NEG (1), POS (0)
TRIGger      80    SET   6     EQUal (0), NOTequal (1), LESSthan (3), GREaterthan (2), INRange (4), OUTRange (5)
TRIGger      81    GET   6     EQU (0), NOT (1), LESS (3), GRE (2), INR (4), OUTR (5)
TRIGger      82    SET   6     RIGHt (1), LEFT (0), EITHer (2)
TRIGger      83    GET   6     RIGH (1), LEFT (0), EITH (2)
TRIGger      84    SET   6     1X (0), 2X (1)
TRIGger      85    GET   6     1X (0), 2X (1)
TRIGger      86    SET   6     SYNCbreak (0), ID (1), DATA (2), IDData (3), SLEep (4), WAKeup (5), ERRor (6)
TRIGger      87    GET   6     SYNC (0), ID (1), DATA (2), IDD (3), SLE (4), WAK (5), ERR (6)
TRIGger      88    SET   6     SYNCbreak (0), DATA (1), CMD (2), STATus (3), ERRor (4)
TRIGger      89    GET   6     SYNC (0), DATA (1), CMD (2), STAT (3), ERR (4)
WAVeform     0     SET   6     CHANnel1 (1), CHANnel2 (2), CHANnel3 (3), CHANnel4 (4), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20)
WAVeform     1     GET   6     CHAN1 (1), CHAN2 (2), CHAN3 (3), CHAN4 (4), D0 (5), D1 (6), D2 (7), D3 (8), D4 (9), D5 (10), D6 (11), D7 (12), D8 (13), D9 (14), D10 (15), D11 (16), D12 (17), D13 (18), D14 (19), D15 (20), MATH1 (37), MATH2 (38), MATH3 (39), MATH4 (40)
WAVeform     2     SET   6     NORMal (0), MAXimum (1), RAW (2)
WAVeform     3     GET   6     NORM (0), MAX (1), RAW (2)
WAVeform     4     SET   6     WORD (1), BYTE (0), ASCii (2)
WAVeform     5     GET   6     WORD (1), BYTE (0), ASC (2)
WAVeform     6     SET   0     
WAVeform     7     GET   0     
WAVeform     8     GET   86    
WAVeform     9     GET   13    
WAVeform     10    GET   2     
```