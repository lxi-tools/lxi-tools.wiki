## Known issues

 * None reported. Feel free to add your own observations.

## SCPI commands

```
ACQuire:AALias                                       #0027                GET 41310024
ACQuire:AMSRate                                      #0032  SET 412119B0                P0_42B1AB64
ACQuire:AVERage                                      #0334  SET 41314070  GET 4131407C  P1_BoolNrf
ACQuire:AVERage:FAST                                 #0033  SET 41310128  GET 41310138  P1_BoolNrf
ACQuire:COMPlete                                     #0017  SET 4130FF00  GET 4130FF0C  P0_42B1EC44
ACQuire:COUNt                                        #0018  SET 4130FF20  GET 4130FF30  P0_42B1EC44
ACQuire:DAALias                                      #0026  SET 41310000  GET 41310010  P0_42B1EC2C
ACQuire:MODE                                         #0019  SET 4130FF44  GET 4130FF50  P0_42B1EC18
ACQuire:MODe                                         #1046  SET 4131F420  GET 4131F42C  P0_42B1A37C
ACQuire:NUMACq                                       #1047                GET 4131F438
ACQuire:NUMAVg                                       #1048  SET 4131F444  GET 4131F450  P0_42B1EC44
ACQuire:NUMEnv                                       #1049  SET 4131F45C  GET 4131F468  P0_42B1EC44
ACQuire:POINts                                       #0020  SET 412119B0  GET 4130FF5C  P0_42B1EBEC
ACQuire:RLENgth                                      #0029  SET 413100B4  GET 413100C4  P0_42B1EC44
ACQuire:RLENgth:AUTO                                 #0030  SET 413100D8  GET 413100E8  P1_BoolNrf
ACQuire:RSIGnal                                      #0028  SET 41310068  GET 413100A8  P0_42B1EBDC
ACQuire:SEGMented:ANALyze                            #0024  SET 4130FFD8
ACQuire:SEGMented:COUNt                              #0022  SET 4130FF90  GET 4130FFA0  P0_42B1EC44
ACQuire:SEGMented:INDex                              #0023  SET 4130FFB4  GET 4130FFC4  P0_42B1EC44
ACQuire:SEGMented:MODE                               #0025  SET 4130FFDC  GET 4130FFEC  P0_42B1EB74
ACQuire:SETup                                        #0016                GET 4130FEE8
ACQuire:SRATe                                        #0031  SET 412119B0  GET 413100FC  P0_42B1EBB8
ACQuire:STATe                                        #1050  SET 4131F474  GET 4131F49C  P0_42B1A338
ACQuire:STOPAfter                                    #1051  SET 4131F4A8  GET 4131F4B4  P0_42B1A350
ACQuire:TYPE                                         #0021  SET 4130FF70  GET 4130FF7C  P0_42B1EBA0
ACTivity                                             #0431  SET 41315D4C  GET 41315D50
AER                                                  #0408                GET 413157EC
AUTOSet                                              #1052  SET 4131F4C0                P0_42B1A314
AUToscale                                            #0409  SET 413157FC                P0_42B1D114
AUToscale:ACQUIREMODE                                #0411  SET 413158DC  GET 413158EC  P0_42B1CF88
AUToscale:AMODE                                      #0411  SET 413158DC  GET 413158EC  P0_42B1CF88
AUToscale:CHANnels                                   #0410  SET 413158B8  GET 413158C8  P0_42B1CF74
AUToscale:FDEBug                                     #0412  SET 41315900  GET 41315910  P1_BoolNrf
BLANk                                                #0432  SET 41315D64                P0_42B1CD60
BUS1:BIT0                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <0>
BUS1:BIT1                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <1>
BUS1:BIT10                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <10>
BUS1:BIT11                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <11>
BUS1:BIT12                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <12>
BUS1:BIT13                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <13>
BUS1:BIT14                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <14>
BUS1:BIT15                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <15>
BUS1:BIT2                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <2>
BUS1:BIT3                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <3>
BUS1:BIT4                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <4>
BUS1:BIT5                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <5>
BUS1:BIT6                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <6>
BUS1:BIT7                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <7>
BUS1:BIT8                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <8>
BUS1:BIT9                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <9>
BUS1:BITS                                            #0123  SET 41310F60  GET 41310FBC  P1_UInt32
BUS1:CLEar                                           #0124  SET 41310FCC
BUS1:DIG0                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <0>
BUS1:DIG1                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <1>
BUS1:DIG10                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <10>
BUS1:DIG11                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <11>
BUS1:DIG12                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <12>
BUS1:DIG13                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <13>
BUS1:DIG14                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <14>
BUS1:DIG15                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <15>
BUS1:DIG2                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <2>
BUS1:DIG3                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <3>
BUS1:DIG4                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <4>
BUS1:DIG5                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <5>
BUS1:DIG6                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <6>
BUS1:DIG7                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <7>
BUS1:DIG8                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <8>
BUS1:DIG9                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <9>
BUS1:DIGITAL0                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <0>
BUS1:DIGITAL1                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <1>
BUS1:DIGITAL10                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <10>
BUS1:DIGITAL11                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <11>
BUS1:DIGITAL12                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <12>
BUS1:DIGITAL13                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <13>
BUS1:DIGITAL14                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <14>
BUS1:DIGITAL15                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <15>
BUS1:DIGITAL2                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <2>
BUS1:DIGITAL3                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <3>
BUS1:DIGITAL4                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <4>
BUS1:DIGITAL5                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <5>
BUS1:DIGITAL6                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <6>
BUS1:DIGITAL7                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <7>
BUS1:DIGITAL8                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <8>
BUS1:DIGITAL9                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <9>
BUS1:DISPlay                                         #0125  SET 41310FD4  GET 41310FE4  P1_BoolNrf
BUS1:LABel                                           #0126  SET 41310FF4  GET 41311004  P1_String
BUS1:MASK                                            #0127  SET 41311014  GET 4131103C  P1_UInt32
BUS1:SETup                                           #0121                GET 41310F2C
BUS2:BIT0                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <0>
BUS2:BIT1                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <1>
BUS2:BIT10                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <10>
BUS2:BIT11                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <11>
BUS2:BIT12                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <12>
BUS2:BIT13                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <13>
BUS2:BIT14                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <14>
BUS2:BIT15                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <15>
BUS2:BIT2                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <2>
BUS2:BIT3                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <3>
BUS2:BIT4                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <4>
BUS2:BIT5                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <5>
BUS2:BIT6                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <6>
BUS2:BIT7                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <7>
BUS2:BIT8                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <8>
BUS2:BIT9                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <9>
BUS2:BITS                                            #0123  SET 41310F60  GET 41310FBC  P1_UInt32
BUS2:CLEar                                           #0124  SET 41310FCC
BUS2:DIG0                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <0>
BUS2:DIG1                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <1>
BUS2:DIG10                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <10>
BUS2:DIG11                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <11>
BUS2:DIG12                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <12>
BUS2:DIG13                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <13>
BUS2:DIG14                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <14>
BUS2:DIG15                                           #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <15>
BUS2:DIG2                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <2>
BUS2:DIG3                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <3>
BUS2:DIG4                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <4>
BUS2:DIG5                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <5>
BUS2:DIG6                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <6>
BUS2:DIG7                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <7>
BUS2:DIG8                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <8>
BUS2:DIG9                                            #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <9>
BUS2:DIGITAL0                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <0>
BUS2:DIGITAL1                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <1>
BUS2:DIGITAL10                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <10>
BUS2:DIGITAL11                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <11>
BUS2:DIGITAL12                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <12>
BUS2:DIGITAL13                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <13>
BUS2:DIGITAL14                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <14>
BUS2:DIGITAL15                                       #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <15>
BUS2:DIGITAL2                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <2>
BUS2:DIGITAL3                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <3>
BUS2:DIGITAL4                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <4>
BUS2:DIGITAL5                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <5>
BUS2:DIGITAL6                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <6>
BUS2:DIGITAL7                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <7>
BUS2:DIGITAL8                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <8>
BUS2:DIGITAL9                                        #0122  SET 41310F40  GET 41310F50  P1_BoolNrf   <9>
BUS2:DISPlay                                         #0125  SET 41310FD4  GET 41310FE4  P1_BoolNrf
BUS2:LABel                                           #0126  SET 41310FF4  GET 41311004  P1_String
BUS2:MASK                                            #0127  SET 41311014  GET 4131103C  P1_UInt32
BUS2:SETup                                           #0121                GET 41310F2C
CALibrate:DATE                                       #0053                GET 41310420
CALibrate:EFBits                                     #0061                GET 4131053C
CALibrate:LABel                                      #0057  SET 41310480  GET 4131048C  P1_String
CALibrate:OUTPut                                     #0060  SET 413104F0  GET 41310530  P0_42B1EAE0
CALibrate:PROTected                                  #0056                GET 41310474
CALibrate:PXI:OUTPut                                 #0064  SET 413105D8                P1_BoolNrf
CALibrate:PXI:RELoad                                 #0063  SET 413105D4
CALibrate:PXI:SNUMber                                #0062                GET 413105C8
CALibrate:PXI:SYNC:COUNt                             #0069  SET 4131060C                P0_42B1EC44
CALibrate:PXI:SYNC:COUT                              #0074  SET 41310654                P0_42B1EC44
CALibrate:PXI:SYNC:FLAG                              #0076  SET 4131066C  GET 41310678  P0_42B1EC44
CALibrate:PXI:SYNC:MAXimum                           #0066                GET 413105F0
CALibrate:PXI:SYNC:MINimum                           #0067                GET 413105FC
CALibrate:PXI:SYNC:PLL                               #0071                GET 41310624
CALibrate:PXI:SYNC:RST                               #0072  SET 41310630  GET 4131063C  P1_BoolNrf
CALibrate:PXI:SYNC:STARt                             #0068  SET 41310608
CALibrate:PXI:SYNC:STATus                            #0065                GET 413105E4
CALibrate:PXI:SYNC:SUM                               #0070                GET 41310618
CALibrate:PXI:SYNC:TDELay                            #0075  SET 41310660                P0_42B1EC44
CALibrate:PXI:SYNC:TRIGger                           #0073  SET 41310648                P1_BoolNrf
CALibrate:STARt                                      #0054  SET 4131043C  GET 4131044C
CALibrate:STATus                                     #0055                GET 41310460
CALibrate:TEMPerature                                #0058                GET 41310498
CALibrate:TIME                                       #0059                GET 413104A4
CDISplay                                             #0130  SET 4131106C
CGRade:LEVels                                        #0150                GET 413113D4
CGRade:LEVels:DISPlay                                #0151  SET 41311410  GET 41311450  P1_BoolNrf
CGRade:RESet                                         #0153  SET 413114D8
CGRade:SCHeme                                        #0152  SET 4131148C  GET 413114CC  P0_42B1E790
CGRade:SOURce                                        #0149  SET 41311388  GET 413113C8  P0_42B1A7DC
CGRade:STATe                                         #0148  SET 4131130C  GET 4131134C  P1_BoolNrf
CH1:BANdwidth                                        #1134  SET 4131FC14  GET 4131FC24  P0_42B19ED4
CH1:CONTROl                                          #1144  SET 4131FD44  GET 4131FD54  P0_42B1A450
CH1:COUPling                                         #0086  SET 41310770  GET 41310780  P0_42B19EA4
CH1:DESKew                                           #1135  SET 4131FC34  GET 4131FC48  P0_42B1EC44
CH1:DISPlay                                          #1133                GET 4131FC04
CH1:ID                                               #1136                GET 4131FC58
CH1:IMPedance                                        #0087  SET 41310794  GET 413107A4  P0_42B19E6C
CH1:INVert                                           #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CH1:OFFSet                                           #1137  SET 4131FC68  GET 4131FC7C  P0_42B1EC44
CH1:POSition                                         #1138  SET 4131FC8C  GET 4131FCA0  P0_42B1EC44
CH1:PRObe                                            #1139  SET 4131FCB0  GET 4131FCC4  P0_42B1EA10
CH1:SCA                                              #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH1:SCAL                                             #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH1:SCALE                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH1:VOLts                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH1:YUNit                                            #1141  SET 4131FCF8  GET 4131FD08  P0_42B19E84
CH2:BANdwidth                                        #1134  SET 4131FC14  GET 4131FC24  P0_42B19ED4
CH2:CONTROl                                          #1144  SET 4131FD44  GET 4131FD54  P0_42B1A450
CH2:COUPling                                         #0086  SET 41310770  GET 41310780  P0_42B19EA4
CH2:DESKew                                           #1135  SET 4131FC34  GET 4131FC48  P0_42B1EC44
CH2:DISPlay                                          #1133                GET 4131FC04
CH2:ID                                               #1136                GET 4131FC58
CH2:IMPedance                                        #0087  SET 41310794  GET 413107A4  P0_42B19E6C
CH2:INVert                                           #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CH2:OFFSet                                           #1137  SET 4131FC68  GET 4131FC7C  P0_42B1EC44
CH2:POSition                                         #1138  SET 4131FC8C  GET 4131FCA0  P0_42B1EC44
CH2:PRObe                                            #1139  SET 4131FCB0  GET 4131FCC4  P0_42B1EA10
CH2:SCA                                              #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH2:SCAL                                             #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH2:SCALE                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH2:VOLts                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH2:YUNit                                            #1141  SET 4131FCF8  GET 4131FD08  P0_42B19E84
CH3:BANdwidth                                        #1134  SET 4131FC14  GET 4131FC24  P0_42B19ED4
CH3:CONTROl                                          #1144  SET 4131FD44  GET 4131FD54  P0_42B1A450
CH3:COUPling                                         #0086  SET 41310770  GET 41310780  P0_42B19EA4
CH3:DESKew                                           #1135  SET 4131FC34  GET 4131FC48  P0_42B1EC44
CH3:DISPlay                                          #1133                GET 4131FC04
CH3:ID                                               #1136                GET 4131FC58
CH3:IMPedance                                        #0087  SET 41310794  GET 413107A4  P0_42B19E6C
CH3:INVert                                           #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CH3:OFFSet                                           #1137  SET 4131FC68  GET 4131FC7C  P0_42B1EC44
CH3:POSition                                         #1138  SET 4131FC8C  GET 4131FCA0  P0_42B1EC44
CH3:PRObe                                            #1139  SET 4131FCB0  GET 4131FCC4  P0_42B1EA10
CH3:SCA                                              #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH3:SCAL                                             #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH3:SCALE                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH3:VOLts                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH3:YUNit                                            #1141  SET 4131FCF8  GET 4131FD08  P0_42B19E84
CH4:BANdwidth                                        #1134  SET 4131FC14  GET 4131FC24  P0_42B19ED4
CH4:CONTROl                                          #1144  SET 4131FD44  GET 4131FD54  P0_42B1A450
CH4:COUPling                                         #0086  SET 41310770  GET 41310780  P0_42B19EA4
CH4:DESKew                                           #1135  SET 4131FC34  GET 4131FC48  P0_42B1EC44
CH4:DISPlay                                          #1133                GET 4131FC04
CH4:ID                                               #1136                GET 4131FC58
CH4:IMPedance                                        #0087  SET 41310794  GET 413107A4  P0_42B19E6C
CH4:INVert                                           #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CH4:OFFSet                                           #1137  SET 4131FC68  GET 4131FC7C  P0_42B1EC44
CH4:POSition                                         #1138  SET 4131FC8C  GET 4131FCA0  P0_42B1EC44
CH4:PRObe                                            #1139  SET 4131FCB0  GET 4131FCC4  P0_42B1EA10
CH4:SCA                                              #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH4:SCAL                                             #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH4:SCALE                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH4:VOLts                                            #1140  SET 4131FCD4  GET 4131FCE8  P0_42B1EC44
CH4:YUNit                                            #1141  SET 4131FCF8  GET 4131FD08  P0_42B19E84
CHAN1:BANDwidth                                      #0084  SET 41310704  GET 41310714  P1_Float32
CHAN1:BWLimit                                        #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHAN1:COUPling                                       #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHAN1:DISPlay                                        #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHAN1:IMPedance                                      #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN1:INPut                                          #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN1:INVert                                         #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHAN1:LABel                                          #0098  SET 4131092C  GET 4131093C  P1_String
CHAN1:OFFSet                                         #0083  SET 413106E0  GET 413106F0  P1_Float64
CHAN1:PROBe                                          #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHAN1:PROBe:HEAD:TYPE                                #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHAN1:PROBe:ID                                       #0090                GET 41310834
CHAN1:PROBe:MMODel                                   #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHAN1:PROBe:RSENse                                   #0096  SET 413108F8  GET 41310908  P1_Float64
CHAN1:PROBe:SERial                                   #0097                GET 4131091C
CHAN1:PROBe:SKEW                                     #0091  SET 41310844  GET 41310854  P1_Float64
CHAN1:PROBe:STYPe                                    #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHAN1:PROBe:ZOOM                                     #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHAN1:PROTection                                     #0102                GET 413109B8
CHAN1:PROTection:CLEar                               #0103  SET 413109C8
CHAN1:RANGe                                          #0082  SET 413106B8  GET 413106CC  P1_Float64
CHAN1:SCALe                                          #0100  SET 41310970  GET 41310980  P1_Float64
CHAN1:SETup                                          #0081                GET 413106A4
CHAN1:UNITs                                          #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHAN1:VERNier                                        #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHAN2:BANDwidth                                      #0084  SET 41310704  GET 41310714  P1_Float32
CHAN2:BWLimit                                        #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHAN2:COUPling                                       #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHAN2:DISPlay                                        #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHAN2:IMPedance                                      #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN2:INPut                                          #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN2:INVert                                         #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHAN2:LABel                                          #0098  SET 4131092C  GET 4131093C  P1_String
CHAN2:OFFSet                                         #0083  SET 413106E0  GET 413106F0  P1_Float64
CHAN2:PROBe                                          #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHAN2:PROBe:HEAD:TYPE                                #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHAN2:PROBe:ID                                       #0090                GET 41310834
CHAN2:PROBe:MMODel                                   #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHAN2:PROBe:RSENse                                   #0096  SET 413108F8  GET 41310908  P1_Float64
CHAN2:PROBe:SERial                                   #0097                GET 4131091C
CHAN2:PROBe:SKEW                                     #0091  SET 41310844  GET 41310854  P1_Float64
CHAN2:PROBe:STYPe                                    #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHAN2:PROBe:ZOOM                                     #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHAN2:PROTection                                     #0102                GET 413109B8
CHAN2:PROTection:CLEar                               #0103  SET 413109C8
CHAN2:RANGe                                          #0082  SET 413106B8  GET 413106CC  P1_Float64
CHAN2:SCALe                                          #0100  SET 41310970  GET 41310980  P1_Float64
CHAN2:SETup                                          #0081                GET 413106A4
CHAN2:UNITs                                          #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHAN2:VERNier                                        #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHAN3:BANDwidth                                      #0084  SET 41310704  GET 41310714  P1_Float32
CHAN3:BWLimit                                        #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHAN3:COUPling                                       #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHAN3:DISPlay                                        #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHAN3:IMPedance                                      #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN3:INPut                                          #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN3:INVert                                         #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHAN3:LABel                                          #0098  SET 4131092C  GET 4131093C  P1_String
CHAN3:OFFSet                                         #0083  SET 413106E0  GET 413106F0  P1_Float64
CHAN3:PROBe                                          #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHAN3:PROBe:HEAD:TYPE                                #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHAN3:PROBe:ID                                       #0090                GET 41310834
CHAN3:PROBe:MMODel                                   #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHAN3:PROBe:RSENse                                   #0096  SET 413108F8  GET 41310908  P1_Float64
CHAN3:PROBe:SERial                                   #0097                GET 4131091C
CHAN3:PROBe:SKEW                                     #0091  SET 41310844  GET 41310854  P1_Float64
CHAN3:PROBe:STYPe                                    #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHAN3:PROBe:ZOOM                                     #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHAN3:PROTection                                     #0102                GET 413109B8
CHAN3:PROTection:CLEar                               #0103  SET 413109C8
CHAN3:RANGe                                          #0082  SET 413106B8  GET 413106CC  P1_Float64
CHAN3:SCALe                                          #0100  SET 41310970  GET 41310980  P1_Float64
CHAN3:SETup                                          #0081                GET 413106A4
CHAN3:UNITs                                          #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHAN3:VERNier                                        #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHAN4:BANDwidth                                      #0084  SET 41310704  GET 41310714  P1_Float32
CHAN4:BWLimit                                        #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHAN4:COUPling                                       #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHAN4:DISPlay                                        #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHAN4:IMPedance                                      #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN4:INPut                                          #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHAN4:INVert                                         #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHAN4:LABel                                          #0098  SET 4131092C  GET 4131093C  P1_String
CHAN4:OFFSet                                         #0083  SET 413106E0  GET 413106F0  P1_Float64
CHAN4:PROBe                                          #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHAN4:PROBe:HEAD:TYPE                                #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHAN4:PROBe:ID                                       #0090                GET 41310834
CHAN4:PROBe:MMODel                                   #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHAN4:PROBe:RSENse                                   #0096  SET 413108F8  GET 41310908  P1_Float64
CHAN4:PROBe:SERial                                   #0097                GET 4131091C
CHAN4:PROBe:SKEW                                     #0091  SET 41310844  GET 41310854  P1_Float64
CHAN4:PROBe:STYPe                                    #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHAN4:PROBe:ZOOM                                     #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHAN4:PROTection                                     #0102                GET 413109B8
CHAN4:PROTection:CLEar                               #0103  SET 413109C8
CHAN4:RANGe                                          #0082  SET 413106B8  GET 413106CC  P1_Float64
CHAN4:SCALe                                          #0100  SET 41310970  GET 41310980  P1_Float64
CHAN4:SETup                                          #0081                GET 413106A4
CHAN4:UNITs                                          #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHAN4:VERNier                                        #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHANNEL1:BANDwidth                                   #0084  SET 41310704  GET 41310714  P1_Float32
CHANNEL1:BWLimit                                     #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHANNEL1:COUPling                                    #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHANNEL1:DISPlay                                     #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHANNEL1:IMPedance                                   #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL1:INPut                                       #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL1:INVert                                      #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHANNEL1:LABel                                       #0098  SET 4131092C  GET 4131093C  P1_String
CHANNEL1:OFFSet                                      #0083  SET 413106E0  GET 413106F0  P1_Float64
CHANNEL1:PROBe                                       #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHANNEL1:PROBe:HEAD:TYPE                             #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHANNEL1:PROBe:ID                                    #0090                GET 41310834
CHANNEL1:PROBe:MMODel                                #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHANNEL1:PROBe:RSENse                                #0096  SET 413108F8  GET 41310908  P1_Float64
CHANNEL1:PROBe:SERial                                #0097                GET 4131091C
CHANNEL1:PROBe:SKEW                                  #0091  SET 41310844  GET 41310854  P1_Float64
CHANNEL1:PROBe:STYPe                                 #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHANNEL1:PROBe:ZOOM                                  #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHANNEL1:PROTection                                  #0102                GET 413109B8
CHANNEL1:PROTection:CLEar                            #0103  SET 413109C8
CHANNEL1:RANGe                                       #0082  SET 413106B8  GET 413106CC  P1_Float64
CHANNEL1:SCALe                                       #0100  SET 41310970  GET 41310980  P1_Float64
CHANNEL1:SETup                                       #0081                GET 413106A4
CHANNEL1:UNITs                                       #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHANNEL1:VERNier                                     #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHANNEL2:BANDwidth                                   #0084  SET 41310704  GET 41310714  P1_Float32
CHANNEL2:BWLimit                                     #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHANNEL2:COUPling                                    #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHANNEL2:DISPlay                                     #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHANNEL2:IMPedance                                   #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL2:INPut                                       #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL2:INVert                                      #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHANNEL2:LABel                                       #0098  SET 4131092C  GET 4131093C  P1_String
CHANNEL2:OFFSet                                      #0083  SET 413106E0  GET 413106F0  P1_Float64
CHANNEL2:PROBe                                       #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHANNEL2:PROBe:HEAD:TYPE                             #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHANNEL2:PROBe:ID                                    #0090                GET 41310834
CHANNEL2:PROBe:MMODel                                #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHANNEL2:PROBe:RSENse                                #0096  SET 413108F8  GET 41310908  P1_Float64
CHANNEL2:PROBe:SERial                                #0097                GET 4131091C
CHANNEL2:PROBe:SKEW                                  #0091  SET 41310844  GET 41310854  P1_Float64
CHANNEL2:PROBe:STYPe                                 #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHANNEL2:PROBe:ZOOM                                  #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHANNEL2:PROTection                                  #0102                GET 413109B8
CHANNEL2:PROTection:CLEar                            #0103  SET 413109C8
CHANNEL2:RANGe                                       #0082  SET 413106B8  GET 413106CC  P1_Float64
CHANNEL2:SCALe                                       #0100  SET 41310970  GET 41310980  P1_Float64
CHANNEL2:SETup                                       #0081                GET 413106A4
CHANNEL2:UNITs                                       #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHANNEL2:VERNier                                     #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHANNEL3:BANDwidth                                   #0084  SET 41310704  GET 41310714  P1_Float32
CHANNEL3:BWLimit                                     #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHANNEL3:COUPling                                    #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHANNEL3:DISPlay                                     #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHANNEL3:IMPedance                                   #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL3:INPut                                       #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL3:INVert                                      #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHANNEL3:LABel                                       #0098  SET 4131092C  GET 4131093C  P1_String
CHANNEL3:OFFSet                                      #0083  SET 413106E0  GET 413106F0  P1_Float64
CHANNEL3:PROBe                                       #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHANNEL3:PROBe:HEAD:TYPE                             #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHANNEL3:PROBe:ID                                    #0090                GET 41310834
CHANNEL3:PROBe:MMODel                                #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHANNEL3:PROBe:RSENse                                #0096  SET 413108F8  GET 41310908  P1_Float64
CHANNEL3:PROBe:SERial                                #0097                GET 4131091C
CHANNEL3:PROBe:SKEW                                  #0091  SET 41310844  GET 41310854  P1_Float64
CHANNEL3:PROBe:STYPe                                 #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHANNEL3:PROBe:ZOOM                                  #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHANNEL3:PROTection                                  #0102                GET 413109B8
CHANNEL3:PROTection:CLEar                            #0103  SET 413109C8
CHANNEL3:RANGe                                       #0082  SET 413106B8  GET 413106CC  P1_Float64
CHANNEL3:SCALe                                       #0100  SET 41310970  GET 41310980  P1_Float64
CHANNEL3:SETup                                       #0081                GET 413106A4
CHANNEL3:UNITs                                       #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHANNEL3:VERNier                                     #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CHANNEL4:BANDwidth                                   #0084  SET 41310704  GET 41310714  P1_Float32
CHANNEL4:BWLimit                                     #0085  SET 41310750  GET 41310760  P1_BoolNrf
CHANNEL4:COUPling                                    #0086  SET 41310770  GET 41310780  P0_42B19EA4
CHANNEL4:DISPlay                                     #0088  SET 413107B8  GET 413107C8  P1_BoolNrf
CHANNEL4:IMPedance                                   #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL4:INPut                                       #0087  SET 41310794  GET 413107A4  P0_42B1EA3C
CHANNEL4:INVert                                      #0099  SET 4131094C  GET 4131095C  P1_BoolNrf
CHANNEL4:LABel                                       #0098  SET 4131092C  GET 4131093C  P1_String
CHANNEL4:OFFSet                                      #0083  SET 413106E0  GET 413106F0  P1_Float64
CHANNEL4:PROBe                                       #0089  SET 413107DC  GET 41310820  P0_42B1EA10
CHANNEL4:PROBe:HEAD:TYPE                             #0093  SET 4131088C  GET 4131089C  P0_42B1E9D0
CHANNEL4:PROBe:ID                                    #0090                GET 41310834
CHANNEL4:PROBe:MMODel                                #0094  SET 413108B0  GET 413108C0  P0_42B1E970
CHANNEL4:PROBe:RSENse                                #0096  SET 413108F8  GET 41310908  P1_Float64
CHANNEL4:PROBe:SERial                                #0097                GET 4131091C
CHANNEL4:PROBe:SKEW                                  #0091  SET 41310844  GET 41310854  P1_Float64
CHANNEL4:PROBe:STYPe                                 #0092  SET 41310868  GET 41310878  P0_42B1E9D8
CHANNEL4:PROBe:ZOOM                                  #0095  SET 413108D4  GET 413108E4  P1_BoolNrf
CHANNEL4:PROTection                                  #0102                GET 413109B8
CHANNEL4:PROTection:CLEar                            #0103  SET 413109C8
CHANNEL4:RANGe                                       #0082  SET 413106B8  GET 413106CC  P1_Float64
CHANNEL4:SCALe                                       #0100  SET 41310970  GET 41310980  P1_Float64
CHANNEL4:SETup                                       #0081                GET 413106A4
CHANNEL4:UNITs                                       #0101  SET 41310994  GET 413109A4  P0_42B1EA60
CHANNEL4:VERNier                                     #0104  SET 413109D0  GET 413109E0  P1_BoolNrf
CLEARMenu                                            #1084  SET 413110A4
CLOCk                                                #0280  SET 41313178  GET 41313184  P1_BoolNrf
CLOCk:FOPLl:SETTling                                 #0283  SET 41313278  GET 413132B8  P1_Float64
CLOCk:FREQuency                                      #0282                GET 4131323C
CLOCk:METHod                                         #0281  SET 41313190  GET 41313230  P0_42B1DDD0
CLOCk:SOPLl:SETTling                                 #0283  SET 41313278  GET 413132B8  P1_Float64
CLS                                                  #0000  SET 4130FE14
COMPliance:USB:AUTosetup                             #0105  SET 41310A24
COMPliance:USB:HUBS                                  #0114  SET 41310DF8  GET 41310E38  P0_42B1EC44
COMPliance:USB:RUN                                   #0106  SET 41310A5C
COMPliance:USB:SOURce:ADJacent                       #0112  SET 41310D00  GET 41310D40  P0_42B1B288
COMPliance:USB:SOURce:DIFFerential                   #0113  SET 41310D7C  GET 41310DBC  P0_42B1B288
COMPliance:USB:SOURce:DMINus                         #0110  SET 41310C08  GET 41310C48  P0_42B1B288
COMPliance:USB:SOURce:DPLus                          #0111  SET 41310C84  GET 41310CC4  P0_42B1B288
COMPliance:USB:TEST                                  #0107  SET 41310A94  GET 41310AD4  P0_42B1E8FC
COMPliance:USB:TEST:CONNection                       #0109  SET 41310B8C  GET 41310BCC  P0_42B1E8B4
COMPliance:USB:TEST:TYPE                             #0108  SET 41310B10  GET 41310B50  P0_42B1E8CC
COUNter                                              #0165                GET 413117B4
COUNter:CURRent                                      #0170                GET 413119B8
COUNter:ENABle                                       #0166  SET 413117F8  GET 41311838  P1_BoolNrf
COUNter:MODE                                         #0169  SET 4131196C  GET 413119AC  P0_42B1E698
COUNter:NDIGits                                      #0167  SET 41311874  GET 413118B4  P0_42B1EC44
COUNter:SOURce                                       #0168  SET 413118F0  GET 41311930  P0_42B1E6FC
COUNter:TOTalize:CLEar                               #0172  SET 41311A40
COUNter:TOTalize:GATE:ENABle                         #0173  SET 41311A80  GET 41311AC0  P1_BoolNrf
COUNter:TOTalize:GATE:POLarity                       #0175  SET 41311B78  GET 41311BB8  P0_42B1B2F0
COUNter:TOTalize:GATE:SOURce                         #0174  SET 41311AFC  GET 41311B3C  P0_42B1A6C8
COUNter:TOTalize:SLOPe                               #0171  SET 413119F4  GET 41311A34  P0_42B1B2F0
CURSor:FUNCtion                                      #1185  SET 4132003C  GET 41320048  P0_42B19D58
CURSor:HBArs:DELTa                                   #1187                GET 4132006C
CURSor:HBArs:POSITION1                               #1188  SET 41320078  GET 41320088  P0_42B1EC44
CURSor:HBArs:POSITION2                               #1189  SET 41320094  GET 413200A4  P0_42B1EC44
CURSor:HBArs:SELect                                  #1190  SET 413200B0  GET 413200BC  P0_42B19D28
CURSor:MODe                                          #1186  SET 41320054  GET 41320060  P0_42B19D10
CURSor:VBArs:DELTa                                   #1193                GET 413200E0
CURSor:VBArs:HDELTa                                  #1192                GET 413200E0
CURSor:VBArs:POSITION1                               #1194  SET 413200EC  GET 413200FC  P0_42B1EC44
CURSor:VBArs:POSITION2                               #1195  SET 41320108  GET 41320118  P0_42B1EC44
CURSor:VBArs:SELect                                  #1191  SET 413200C8  GET 413200D4  P0_42B19D28
CURVe                                                #1156                GET 412119B0
DATE                                                 #1045                GET 4131F414
DATa:ENCdg                                           #1161  SET 4131FEA8  GET 4131FEB4  P0_42B19D84
DATa:SOUrce                                          #1158  SET 4131F2F4  GET 4131F300  P0_42B1A450
DATa:STARt                                           #1159  SET 4131FF54  GET 4131FE90  P0_42B1EC44
DATa:STOP                                            #1160  SET 4131FF54  GET 4131FE9C  P0_42B1EC44
DATa:WIDth                                           #1157  SET 4131FE78  GET 4131FE84  P0_42B1EC44
DEBug:COMMand                                        #1202  SET 413201A8                P1_String
DEBug:GAIN                                           #1204  SET 413201C8  GET 413201E4  P0_42B1AB64
DEBug:GAIN:PREFerence                                #1205                GET 41320224
DEBug:QUERy                                          #1203                GET 413201B4
DEMO                                                 #1206                GET 41320240
DEMO:CLKrate                                         #1208  SET 4132026C  GET 4132027C  P0_42B1EC44
DEMO:FUNCtion                                        #1210  SET 413202E4  GET 41320324  P0_42B1AAF8
DEMO:FUNCtion:PHASe:PHASe                            #1211  SET 41320360  GET 413203A0  P1_Float32
DEMO:GLITch                                          #1209  SET 41320290  GET 413202A0  P0_42B1EC44
DEMO:OUTPut                                          #1207  SET 41320254  GET 41320260  P1_BoolNrf
DIG                                                  #0413  SET 41315924                P0_42B1CF34
DIG0:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG0:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG0:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG0:SETup                                           #0115                GET 41310E44
DIG0:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG0:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG10:DISPlay                                        #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG10:LABel                                          #0117  SET 41310E78  GET 41310E88  P1_String
DIG10:POSition                                       #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG10:SETup                                          #0115                GET 41310E44
DIG10:SIZE                                           #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG10:THReshold                                      #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG11:DISPlay                                        #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG11:LABel                                          #0117  SET 41310E78  GET 41310E88  P1_String
DIG11:POSition                                       #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG11:SETup                                          #0115                GET 41310E44
DIG11:SIZE                                           #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG11:THReshold                                      #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG12:DISPlay                                        #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG12:LABel                                          #0117  SET 41310E78  GET 41310E88  P1_String
DIG12:POSition                                       #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG12:SETup                                          #0115                GET 41310E44
DIG12:SIZE                                           #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG12:THReshold                                      #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG13:DISPlay                                        #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG13:LABel                                          #0117  SET 41310E78  GET 41310E88  P1_String
DIG13:POSition                                       #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG13:SETup                                          #0115                GET 41310E44
DIG13:SIZE                                           #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG13:THReshold                                      #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG14:DISPlay                                        #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG14:LABel                                          #0117  SET 41310E78  GET 41310E88  P1_String
DIG14:POSition                                       #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG14:SETup                                          #0115                GET 41310E44
DIG14:SIZE                                           #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG14:THReshold                                      #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG15:DISPlay                                        #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG15:LABel                                          #0117  SET 41310E78  GET 41310E88  P1_String
DIG15:POSition                                       #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG15:SETup                                          #0115                GET 41310E44
DIG15:SIZE                                           #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG15:THReshold                                      #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG1:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG1:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG1:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG1:SETup                                           #0115                GET 41310E44
DIG1:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG1:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG2:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG2:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG2:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG2:SETup                                           #0115                GET 41310E44
DIG2:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG2:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG3:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG3:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG3:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG3:SETup                                           #0115                GET 41310E44
DIG3:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG3:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG4:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG4:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG4:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG4:SETup                                           #0115                GET 41310E44
DIG4:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG4:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG5:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG5:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG5:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG5:SETup                                           #0115                GET 41310E44
DIG5:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG5:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG6:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG6:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG6:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG6:SETup                                           #0115                GET 41310E44
DIG6:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG6:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG7:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG7:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG7:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG7:SETup                                           #0115                GET 41310E44
DIG7:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG7:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG8:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG8:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG8:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG8:SETup                                           #0115                GET 41310E44
DIG8:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG8:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIG9:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIG9:LABel                                           #0117  SET 41310E78  GET 41310E88  P1_String
DIG9:POSition                                        #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIG9:SETup                                           #0115                GET 41310E44
DIG9:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIG9:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL0:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL0:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL0:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL0:SETup                                       #0115                GET 41310E44
DIGITAL0:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL0:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL10:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL10:LABel                                      #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL10:POSition                                   #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL10:SETup                                      #0115                GET 41310E44
DIGITAL10:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL10:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL11:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL11:LABel                                      #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL11:POSition                                   #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL11:SETup                                      #0115                GET 41310E44
DIGITAL11:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL11:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL12:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL12:LABel                                      #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL12:POSition                                   #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL12:SETup                                      #0115                GET 41310E44
DIGITAL12:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL12:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL13:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL13:LABel                                      #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL13:POSition                                   #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL13:SETup                                      #0115                GET 41310E44
DIGITAL13:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL13:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL14:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL14:LABel                                      #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL14:POSition                                   #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL14:SETup                                      #0115                GET 41310E44
DIGITAL14:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL14:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL15:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL15:LABel                                      #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL15:POSition                                   #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL15:SETup                                      #0115                GET 41310E44
DIGITAL15:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL15:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL1:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL1:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL1:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL1:SETup                                       #0115                GET 41310E44
DIGITAL1:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL1:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL2:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL2:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL2:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL2:SETup                                       #0115                GET 41310E44
DIGITAL2:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL2:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL3:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL3:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL3:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL3:SETup                                       #0115                GET 41310E44
DIGITAL3:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL3:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL4:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL4:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL4:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL4:SETup                                       #0115                GET 41310E44
DIGITAL4:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL4:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL5:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL5:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL5:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL5:SETup                                       #0115                GET 41310E44
DIGITAL5:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL5:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL6:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL6:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL6:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL6:SETup                                       #0115                GET 41310E44
DIGITAL6:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL6:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL7:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL7:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL7:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL7:SETup                                       #0115                GET 41310E44
DIGITAL7:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL7:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL8:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL8:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL8:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL8:SETup                                       #0115                GET 41310E44
DIGITAL8:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL8:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITAL9:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
DIGITAL9:LABel                                       #0117  SET 41310E78  GET 41310E88  P1_String
DIGITAL9:POSition                                    #0118  SET 41310E98  GET 41310EA8  P1_Int16
DIGITAL9:SETup                                       #0115                GET 41310E44
DIGITAL9:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
DIGITAL9:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
DIGITIZE                                             #0413  SET 41315924                P0_42B1CF34
DISPlay:ANN                                          #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <0>
DISPlay:ANN1                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <0>
DISPlay:ANN10                                        #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <9>
DISPlay:ANN10:BACKground                             #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN10:COLor                                  #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN10:TEXT                                   #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN10:X1Position                             #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN10:Y1Position                             #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN1:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN1:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN1:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN1:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN1:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN2                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <1>
DISPlay:ANN2:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN2:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN2:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN2:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN2:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN3                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <2>
DISPlay:ANN3:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN3:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN3:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN3:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN3:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN4                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <3>
DISPlay:ANN4:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN4:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN4:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN4:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN4:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN5                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <4>
DISPlay:ANN5:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN5:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN5:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN5:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN5:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN6                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <5>
DISPlay:ANN6:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN6:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN6:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN6:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN6:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN7                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <6>
DISPlay:ANN7:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN7:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN7:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN7:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN7:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN8                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <7>
DISPlay:ANN8:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN8:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN8:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN8:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN8:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN9                                         #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <8>
DISPlay:ANN9:BACKground                              #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN9:COLor                                   #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN9:TEXT                                    #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN9:X1Position                              #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN9:Y1Position                              #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANN:BACKground                               #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANN:COLor                                    #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANN:TEXT                                     #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANN:X1Position                               #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANN:Y1Position                               #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION                                   #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <0>
DISPlay:ANNOTATION1                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <0>
DISPlay:ANNOTATION10                                 #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <9>
DISPlay:ANNOTATION10:BACKground                      #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION10:COLor                           #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION10:TEXT                            #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION10:X1Position                      #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION10:Y1Position                      #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION1:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION1:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION1:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION1:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION1:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION2                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <1>
DISPlay:ANNOTATION2:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION2:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION2:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION2:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION2:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION3                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <2>
DISPlay:ANNOTATION3:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION3:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION3:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION3:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION3:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION4                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <3>
DISPlay:ANNOTATION4:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION4:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION4:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION4:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION4:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION5                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <4>
DISPlay:ANNOTATION5:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION5:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION5:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION5:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION5:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION6                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <5>
DISPlay:ANNOTATION6:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION6:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION6:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION6:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION6:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION7                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <6>
DISPlay:ANNOTATION7:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION7:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION7:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION7:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION7:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION8                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <7>
DISPlay:ANNOTATION8:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION8:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION8:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION8:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION8:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION9                                  #0139  SET 413111A0  GET 413111B0  P1_BoolNrf   <8>
DISPlay:ANNOTATION9:BACKground                       #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION9:COLor                            #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION9:TEXT                             #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION9:X1Position                       #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION9:Y1Position                       #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:ANNOTATION:BACKground                        #0142  SET 41311204  GET 41311214  P0_42B1E7F4
DISPlay:ANNOTATION:COLor                             #0141  SET 413111E0  GET 413111F0  P0_42B1E83C
DISPlay:ANNOTATION:TEXT                              #0140  SET 413111C0  GET 413111D0  P1_String
DISPlay:ANNOTATION:X1Position                        #0143  SET 41311228  GET 41311238  P0_42B1EC44
DISPlay:ANNOTATION:Y1Position                        #0144  SET 4131124C  GET 4131125C  P0_42B1EC44
DISPlay:BACKlight                                    #0129  SET 41311060                P1_BoolNrf
DISPlay:CGRade:LEVels                                #0150                GET 413113D4
DISPlay:CGRade:SCHeme                                #0152  SET 4131148C  GET 413114CC  P0_42B1E790
DISPlay:CGRade:SOURce                                #0149  SET 41311388  GET 413113C8  P0_42B1A7DC
DISPlay:CGRade:STATe                                 #0148  SET 4131130C  GET 4131134C  P1_BoolNrf
DISPlay:CLEar                                        #0130  SET 4131106C
DISPlay:CONNect                                      #0134  SET 413110DC  GET 413110EC  P1_BoolNrf
DISPlay:DATA                                         #0135                GET 41311100
DISPlay:GRATicule:ALABels                            #0145  SET 41311270  GET 41311280  P1_BoolNrf
DISPlay:GRATicule:INTensity                          #0146  SET 41311294  GET 413112A4  P0_42B1EC44
DISPlay:GRATicule:TYPE                               #0147  SET 413112B8  GET 413112C8  P0_42B1E76C
DISPlay:HEADer                                       #0154                GET 413114E8
DISPlay:INT:WAV                                      #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INT:WAVE                                     #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INT:WAVEFORM                                 #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INTENSIT:WAV                                 #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INTENSIT:WAVE                                #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INTENSIT:WAVEFORM                            #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INTENSITY:WAV                                #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INTENSITY:WAVE                               #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:INTENSITY:WAVEFORM                           #0136  SET 4131114C  GET 4131115C  P0_42B1EC44
DISPlay:LABList                                      #0132  SET 413110A0  GET 413110A4  P1_FileDef
DISPlay:LABel                                        #0131  SET 4131107C  GET 4131108C  P1_BoolNrf
DISPlay:LLISt                                        #0132  SET 413110A0  GET 413110A4  P1_FileDef
DISPlay:MENU                                         #0847  SET 4131D030                P0_42B1B87C
DISPlay:MESSage:CLEar                                #0155  SET 413114F4
DISPlay:PERSistence                                  #0133  SET 413110A8  GET 413110D0  P0_42B1E85C
DISPlay:SETup                                        #0128                GET 4131104C
DISPlay:SIDebar                                      #0137  SET 41311170                P0_42B1E7D4
DISPlay:TRANsparent                                  #0138  SET 4131117C  GET 4131118C  P0_42B1E778
DISPlay:VECTors                                      #0134  SET 413110DC  GET 413110EC  P1_BoolNrf
DISplay:INTENSITy:BACKLight                          #1200  SET 41320178  GET 41320184  P0_42B19CF8
DISplay:INTENSITy:WAVEform                           #1201  SET 41320190  GET 4132019C  P1_Int32
DISplay:PERSistence                                  #1198  SET 41320140  GET 41320168  P0_42B19CD8
DISplay:PERSistence:CLEAR                            #1199  SET 41320174
DVM:ARANge                                           #0162  SET 41311750  GET 41311790  P1_BoolNrf
DVM:CURRent                                          #0163                GET 4131179C
DVM:ENABle                                           #0159  SET 413115DC  GET 4131161C  P1_BoolNrf
DVM:FREQuency                                        #0164                GET 413117A8
DVM:MODE                                             #0161  SET 413116D4  GET 41311714  P0_42B1E6A8
DVM:SOURce                                           #0160  SET 41311658  GET 41311698  P0_42B1A6C8
ESE                                                  #0001  SET 4130FE18  GET 4130FE28  P1_Int32
ESR                                                  #0002                GET 4130FE38
EVMsg                                                #0810                GET 4131CC00
EXTernal:BWLimit                                     #0177  SET 41311BDC  GET 41311BE8  P1_BoolNrf
EXTernal:PROBe                                       #0178  SET 41311BF4  GET 41311C1C  P0_42B1EA10
EXTernal:RANGe                                       #0179  SET 41311C30  GET 41311C40  P1_Float64
EXTernal:SETup                                       #0176                GET 41311BC4
EXTernal:UNITs                                       #0180  SET 41311C54  GET 41311C64  P0_42B1EA60
FFT                                                  #0181                GET 41311C78
FFT1                                                 #0181                GET 41311C78
FFT1:AUToscale                                       #0189  SET 41311D74
FFT1:AVERage:COUNt                                   #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FFT1:BUS:CLOCk                                       #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FFT1:BUS:SLOPe                                       #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FFT1:BUS:YINCrement                                  #0218  SET 41312370  GET 413123B0  P1_Float64
FFT1:BUS:YORigin                                     #0217  SET 413122F4  GET 41312334  P1_Float64
FFT1:BUS:YUNits                                      #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FFT1:CLEar                                           #0185  SET 41311CF8
FFT1:DISPlay                                         #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FFT1:DMODe                                           #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FFT1:FFT:BSIZe                                       #0201                GET 41311EF0
FFT1:FFT:CENTer                                      #0195  SET 41311E28  GET 41311E38  P1_Float64
FFT1:FFT:DETection:POINts                            #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FFT1:FFT:DETection:TYPE                              #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FFT1:FFT:FREQuency:STARt                             #0210  SET 413120C4  GET 413120D4  P1_Float64
FFT1:FFT:FREQuency:STOP                              #0211  SET 413120E8  GET 413120F8  P1_Float64
FFT1:FFT:GATE                                        #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FFT1:FFT:PHASe:REFerence                             #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FFT1:FFT:RBWidth                                     #0202                GET 41311F04
FFT1:FFT:READ1                                       #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FFT1:FFT:READ2                                       #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FFT1:FFT:READOUT1                                    #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FFT1:FFT:READOUT2                                    #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FFT1:FFT:SPAN                                        #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FFT1:FFT:SRATe                                       #0200                GET 41311EDC
FFT1:FFT:VTYPe                                       #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FFT1:FFT:WINDow                                      #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FFT1:FREQuency:HIGHpass                              #0209  SET 41312078  GET 413120B8  P1_Float64
FFT1:FREQuency:LOWPass                               #0208  SET 41311FFC  GET 4131203C  P1_Float64
FFT1:FREQuency:STARt                                 #0210  SET 413120C4  GET 413120D4  P1_Float64
FFT1:FREQuency:STOP                                  #0211  SET 413120E8  GET 413120F8  P1_Float64
FFT1:GOFT:OPERation                                  #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FFT1:GOFT:SOUR1                                      #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FFT1:GOFT:SOUR2                                      #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FFT1:GOFT:SOURCE1                                    #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FFT1:GOFT:SOURCE2                                    #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FFT1:INTegrate:IOFFset                               #0214  SET 413121A8  GET 413121B8  P1_Float64
FFT1:LINear:GAIN                                     #0215  SET 413121FC  GET 4131223C  P1_Float64
FFT1:LINear:OFFSet                                   #0216  SET 41312278  GET 413122B8  P1_Float64
FFT1:MLOG:CLEar                                      #0224  SET 41312658
FFT1:MLOG:LENGth                                     #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FFT1:MLOG:NMEasurement                               #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FFT1:MLOG:TMINimum                                   #0226  SET 4131270C  GET 4131274C  P1_Float64
FFT1:OFFSet                                          #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FFT1:OPERation                                       #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FFT1:RANGe                                           #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FFT1:REFerence                                       #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FFT1:SCALe                                           #0187  SET 41311D30  GET 41311D40  P1_Float64
FFT1:SETup                                           #0181                GET 41311C78
FFT1:SMOoth:POINts                                   #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FFT1:SOUR                                            #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FFT1:SOUR1                                           #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FFT1:SOUR2                                           #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FFT1:SOURCE                                          #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FFT1:SOURCE1                                         #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FFT1:SOURCE2                                         #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FFT1:TRENd:MEASurement                               #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FFT1:TRENd:NMEasurement                              #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FFT1:VIEW                                            #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FFT:AUToscale                                        #0189  SET 41311D74
FFT:AVERage:COUNt                                    #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FFT:BUS:CLOCk                                        #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FFT:BUS:SLOPe                                        #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FFT:BUS:YINCrement                                   #0218  SET 41312370  GET 413123B0  P1_Float64
FFT:BUS:YORigin                                      #0217  SET 413122F4  GET 41312334  P1_Float64
FFT:BUS:YUNits                                       #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FFT:CLEar                                            #0185  SET 41311CF8
FFT:DISPlay                                          #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FFT:DMODe                                            #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FFT:FFT:BSIZe                                        #0201                GET 41311EF0
FFT:FFT:CENTer                                       #0195  SET 41311E28  GET 41311E38  P1_Float64
FFT:FFT:DETection:POINts                             #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FFT:FFT:DETection:TYPE                               #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FFT:FFT:FREQuency:STARt                              #0210  SET 413120C4  GET 413120D4  P1_Float64
FFT:FFT:FREQuency:STOP                               #0211  SET 413120E8  GET 413120F8  P1_Float64
FFT:FFT:GATE                                         #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FFT:FFT:PHASe:REFerence                              #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FFT:FFT:RBWidth                                      #0202                GET 41311F04
FFT:FFT:READ1                                        #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FFT:FFT:READ2                                        #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FFT:FFT:READOUT1                                     #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FFT:FFT:READOUT2                                     #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FFT:FFT:SPAN                                         #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FFT:FFT:SRATe                                        #0200                GET 41311EDC
FFT:FFT:VTYPe                                        #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FFT:FFT:WINDow                                       #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FFT:FREQuency:HIGHpass                               #0209  SET 41312078  GET 413120B8  P1_Float64
FFT:FREQuency:LOWPass                                #0208  SET 41311FFC  GET 4131203C  P1_Float64
FFT:FREQuency:STARt                                  #0210  SET 413120C4  GET 413120D4  P1_Float64
FFT:FREQuency:STOP                                   #0211  SET 413120E8  GET 413120F8  P1_Float64
FFT:GOFT:OPERation                                   #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FFT:GOFT:SOUR1                                       #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FFT:GOFT:SOUR2                                       #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FFT:GOFT:SOURCE1                                     #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FFT:GOFT:SOURCE2                                     #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FFT:INTegrate:IOFFset                                #0214  SET 413121A8  GET 413121B8  P1_Float64
FFT:LINear:GAIN                                      #0215  SET 413121FC  GET 4131223C  P1_Float64
FFT:LINear:OFFSet                                    #0216  SET 41312278  GET 413122B8  P1_Float64
FFT:MLOG:CLEar                                       #0224  SET 41312658
FFT:MLOG:LENGth                                      #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FFT:MLOG:NMEasurement                                #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FFT:MLOG:TMINimum                                    #0226  SET 4131270C  GET 4131274C  P1_Float64
FFT:OFFSet                                           #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FFT:OPERation                                        #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FFT:RANGe                                            #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FFT:REFerence                                        #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FFT:SCALe                                            #0187  SET 41311D30  GET 41311D40  P1_Float64
FFT:SETup                                            #0181                GET 41311C78
FFT:SMOoth:POINts                                    #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FFT:SOUR                                             #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FFT:SOUR1                                            #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FFT:SOUR2                                            #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FFT:SOURCE                                           #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FFT:SOURCE1                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FFT:SOURCE2                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FFT:TRENd:MEASurement                                #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FFT:TRENd:NMEasurement                               #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FFT:VIEW                                             #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FRANalysis                                           #0034                GET 4131014C               <2>
FRANalysis:APPLy                                     #0035  SET 41310160
FRANalysis:DATA                                      #0036                GET 41310168
FRANalysis:ENABle                                    #0041  SET 413101D0  GET 413101E0  P1_BoolNrf
FRANalysis:FREQuency:MAXimum                         #0043  SET 41310218  GET 41310228  P1_Float64
FRANalysis:FREQuency:MINimum                         #0042  SET 413101F4  GET 41310204  P1_Float64
FRANalysis:FREQuency:MODE                            #0045  SET 41310260  GET 41310270  P0_42B1EB60
FRANalysis:FREQuency:SINGle                          #0044  SET 4131023C  GET 4131024C  P1_Float64
FRANalysis:FREQuency:STARt                           #0042  SET 413101F4  GET 41310204  P1_Float64
FRANalysis:FREQuency:STOP                            #0043  SET 41310218  GET 41310228  P1_Float64
FRANalysis:PPDecade                                  #0049  SET 41310330  GET 41310340  P0_42B1EC44
FRANalysis:RUN                                       #0035  SET 41310160
FRANalysis:SOURce:INPut                              #0046  SET 41310284  GET 41310294  P0_42B1A6C8
FRANalysis:SOURce:OUTPut                             #0047  SET 413102A8  GET 413102B8  P0_42B1A6C8
FRANalysis:TRACe                                     #0048  SET 413102CC  GET 41310320  P0_42B1EB04
FRANalysis:WGEN:LOAD                                 #0052  SET 413103FC  GET 4131040C  P0_42B1A958
FRANalysis:WGEN:VOLTage                              #0050  SET 41310354  GET 4131039C  P1_Float64
FRANalysis:WGEN:VOLTage:PROFile                      #0051  SET 413103D8  GET 413103E8  P1_BoolNrf
FUNC                                                 #0181                GET 41311C78
FUNC1                                                #0181                GET 41311C78               <0>
FUNC1:AUToscale                                      #0189  SET 41311D74
FUNC1:AVERage:COUNt                                  #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNC1:BUS:CLOCk                                      #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNC1:BUS:SLOPe                                      #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNC1:BUS:YINCrement                                 #0218  SET 41312370  GET 413123B0  P1_Float64
FUNC1:BUS:YORigin                                    #0217  SET 413122F4  GET 41312334  P1_Float64
FUNC1:BUS:YUNits                                     #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNC1:CLEar                                          #0185  SET 41311CF8
FUNC1:DISPlay                                        #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC1:DMODe                                          #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNC1:FFT:BSIZe                                      #0201                GET 41311EF0
FUNC1:FFT:CENTer                                     #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNC1:FFT:DETection:POINts                           #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNC1:FFT:DETection:TYPE                             #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNC1:FFT:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC1:FFT:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC1:FFT:GATE                                       #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNC1:FFT:PHASe:REFerence                            #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNC1:FFT:RBWidth                                    #0202                GET 41311F04
FUNC1:FFT:READ1                                      #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC1:FFT:READ2                                      #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC1:FFT:READOUT1                                   #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC1:FFT:READOUT2                                   #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC1:FFT:SPAN                                       #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNC1:FFT:SRATe                                      #0200                GET 41311EDC
FUNC1:FFT:VTYPe                                      #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNC1:FFT:WINDow                                     #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNC1:FREQuency:HIGHpass                             #0209  SET 41312078  GET 413120B8  P1_Float64
FUNC1:FREQuency:LOWPass                              #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNC1:FREQuency:STARt                                #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC1:FREQuency:STOP                                 #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC1:GOFT:OPERation                                 #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNC1:GOFT:SOUR1                                     #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC1:GOFT:SOUR2                                     #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC1:GOFT:SOURCE1                                   #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC1:GOFT:SOURCE2                                   #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC1:INTegrate:IOFFset                              #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNC1:LINear:GAIN                                    #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNC1:LINear:OFFSet                                  #0216  SET 41312278  GET 413122B8  P1_Float64
FUNC1:MLOG:CLEar                                     #0224  SET 41312658
FUNC1:MLOG:LENGth                                    #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNC1:MLOG:NMEasurement                              #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNC1:MLOG:TMINimum                                  #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNC1:OFFSet                                         #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC1:OPERation                                      #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNC1:RANGe                                          #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNC1:REFerence                                      #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC1:SCALe                                          #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNC1:SETup                                          #0181                GET 41311C78
FUNC1:SMOoth:POINts                                  #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNC1:SOUR                                           #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC1:SOUR1                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC1:SOUR2                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC1:SOURCE                                         #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC1:SOURCE1                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC1:SOURCE2                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC1:TRENd:MEASurement                              #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNC1:TRENd:NMEasurement                             #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNC1:VIEW                                           #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC2                                                #0181                GET 41311C78               <1>
FUNC2:AUToscale                                      #0189  SET 41311D74
FUNC2:AVERage:COUNt                                  #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNC2:BUS:CLOCk                                      #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNC2:BUS:SLOPe                                      #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNC2:BUS:YINCrement                                 #0218  SET 41312370  GET 413123B0  P1_Float64
FUNC2:BUS:YORigin                                    #0217  SET 413122F4  GET 41312334  P1_Float64
FUNC2:BUS:YUNits                                     #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNC2:CLEar                                          #0185  SET 41311CF8
FUNC2:DISPlay                                        #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC2:DMODe                                          #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNC2:FFT:BSIZe                                      #0201                GET 41311EF0
FUNC2:FFT:CENTer                                     #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNC2:FFT:DETection:POINts                           #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNC2:FFT:DETection:TYPE                             #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNC2:FFT:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC2:FFT:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC2:FFT:GATE                                       #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNC2:FFT:PHASe:REFerence                            #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNC2:FFT:RBWidth                                    #0202                GET 41311F04
FUNC2:FFT:READ1                                      #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC2:FFT:READ2                                      #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC2:FFT:READOUT1                                   #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC2:FFT:READOUT2                                   #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC2:FFT:SPAN                                       #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNC2:FFT:SRATe                                      #0200                GET 41311EDC
FUNC2:FFT:VTYPe                                      #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNC2:FFT:WINDow                                     #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNC2:FREQuency:HIGHpass                             #0209  SET 41312078  GET 413120B8  P1_Float64
FUNC2:FREQuency:LOWPass                              #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNC2:FREQuency:STARt                                #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC2:FREQuency:STOP                                 #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC2:GOFT:OPERation                                 #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNC2:GOFT:SOUR1                                     #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC2:GOFT:SOUR2                                     #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC2:GOFT:SOURCE1                                   #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC2:GOFT:SOURCE2                                   #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC2:INTegrate:IOFFset                              #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNC2:LINear:GAIN                                    #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNC2:LINear:OFFSet                                  #0216  SET 41312278  GET 413122B8  P1_Float64
FUNC2:MLOG:CLEar                                     #0224  SET 41312658
FUNC2:MLOG:LENGth                                    #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNC2:MLOG:NMEasurement                              #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNC2:MLOG:TMINimum                                  #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNC2:OFFSet                                         #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC2:OPERation                                      #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNC2:RANGe                                          #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNC2:REFerence                                      #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC2:SCALe                                          #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNC2:SETup                                          #0181                GET 41311C78
FUNC2:SMOoth:POINts                                  #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNC2:SOUR                                           #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC2:SOUR1                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC2:SOUR2                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC2:SOURCE                                         #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC2:SOURCE1                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC2:SOURCE2                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC2:TRENd:MEASurement                              #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNC2:TRENd:NMEasurement                             #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNC2:VIEW                                           #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC3                                                #0181                GET 41311C78               <2>
FUNC3:AUToscale                                      #0189  SET 41311D74
FUNC3:AVERage:COUNt                                  #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNC3:BUS:CLOCk                                      #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNC3:BUS:SLOPe                                      #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNC3:BUS:YINCrement                                 #0218  SET 41312370  GET 413123B0  P1_Float64
FUNC3:BUS:YORigin                                    #0217  SET 413122F4  GET 41312334  P1_Float64
FUNC3:BUS:YUNits                                     #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNC3:CLEar                                          #0185  SET 41311CF8
FUNC3:DISPlay                                        #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC3:DMODe                                          #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNC3:FFT:BSIZe                                      #0201                GET 41311EF0
FUNC3:FFT:CENTer                                     #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNC3:FFT:DETection:POINts                           #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNC3:FFT:DETection:TYPE                             #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNC3:FFT:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC3:FFT:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC3:FFT:GATE                                       #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNC3:FFT:PHASe:REFerence                            #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNC3:FFT:RBWidth                                    #0202                GET 41311F04
FUNC3:FFT:READ1                                      #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC3:FFT:READ2                                      #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC3:FFT:READOUT1                                   #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC3:FFT:READOUT2                                   #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC3:FFT:SPAN                                       #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNC3:FFT:SRATe                                      #0200                GET 41311EDC
FUNC3:FFT:VTYPe                                      #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNC3:FFT:WINDow                                     #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNC3:FREQuency:HIGHpass                             #0209  SET 41312078  GET 413120B8  P1_Float64
FUNC3:FREQuency:LOWPass                              #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNC3:FREQuency:STARt                                #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC3:FREQuency:STOP                                 #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC3:GOFT:OPERation                                 #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNC3:GOFT:SOUR1                                     #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC3:GOFT:SOUR2                                     #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC3:GOFT:SOURCE1                                   #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC3:GOFT:SOURCE2                                   #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC3:INTegrate:IOFFset                              #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNC3:LINear:GAIN                                    #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNC3:LINear:OFFSet                                  #0216  SET 41312278  GET 413122B8  P1_Float64
FUNC3:MLOG:CLEar                                     #0224  SET 41312658
FUNC3:MLOG:LENGth                                    #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNC3:MLOG:NMEasurement                              #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNC3:MLOG:TMINimum                                  #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNC3:OFFSet                                         #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC3:OPERation                                      #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNC3:RANGe                                          #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNC3:REFerence                                      #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC3:SCALe                                          #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNC3:SETup                                          #0181                GET 41311C78
FUNC3:SMOoth:POINts                                  #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNC3:SOUR                                           #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC3:SOUR1                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC3:SOUR2                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC3:SOURCE                                         #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC3:SOURCE1                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC3:SOURCE2                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC3:TRENd:MEASurement                              #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNC3:TRENd:NMEasurement                             #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNC3:VIEW                                           #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC4                                                #0181                GET 41311C78               <3>
FUNC4:AUToscale                                      #0189  SET 41311D74
FUNC4:AVERage:COUNt                                  #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNC4:BUS:CLOCk                                      #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNC4:BUS:SLOPe                                      #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNC4:BUS:YINCrement                                 #0218  SET 41312370  GET 413123B0  P1_Float64
FUNC4:BUS:YORigin                                    #0217  SET 413122F4  GET 41312334  P1_Float64
FUNC4:BUS:YUNits                                     #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNC4:CLEar                                          #0185  SET 41311CF8
FUNC4:DISPlay                                        #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC4:DMODe                                          #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNC4:FFT:BSIZe                                      #0201                GET 41311EF0
FUNC4:FFT:CENTer                                     #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNC4:FFT:DETection:POINts                           #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNC4:FFT:DETection:TYPE                             #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNC4:FFT:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC4:FFT:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC4:FFT:GATE                                       #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNC4:FFT:PHASe:REFerence                            #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNC4:FFT:RBWidth                                    #0202                GET 41311F04
FUNC4:FFT:READ1                                      #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC4:FFT:READ2                                      #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC4:FFT:READOUT1                                   #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC4:FFT:READOUT2                                   #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC4:FFT:SPAN                                       #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNC4:FFT:SRATe                                      #0200                GET 41311EDC
FUNC4:FFT:VTYPe                                      #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNC4:FFT:WINDow                                     #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNC4:FREQuency:HIGHpass                             #0209  SET 41312078  GET 413120B8  P1_Float64
FUNC4:FREQuency:LOWPass                              #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNC4:FREQuency:STARt                                #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC4:FREQuency:STOP                                 #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC4:GOFT:OPERation                                 #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNC4:GOFT:SOUR1                                     #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC4:GOFT:SOUR2                                     #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC4:GOFT:SOURCE1                                   #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC4:GOFT:SOURCE2                                   #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC4:INTegrate:IOFFset                              #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNC4:LINear:GAIN                                    #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNC4:LINear:OFFSet                                  #0216  SET 41312278  GET 413122B8  P1_Float64
FUNC4:MLOG:CLEar                                     #0224  SET 41312658
FUNC4:MLOG:LENGth                                    #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNC4:MLOG:NMEasurement                              #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNC4:MLOG:TMINimum                                  #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNC4:OFFSet                                         #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC4:OPERation                                      #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNC4:RANGe                                          #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNC4:REFerence                                      #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC4:SCALe                                          #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNC4:SETup                                          #0181                GET 41311C78
FUNC4:SMOoth:POINts                                  #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNC4:SOUR                                           #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC4:SOUR1                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC4:SOUR2                                          #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC4:SOURCE                                         #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC4:SOURCE1                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC4:SOURCE2                                        #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC4:TRENd:MEASurement                              #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNC4:TRENd:NMEasurement                             #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNC4:VIEW                                           #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC:AUToscale                                       #0189  SET 41311D74
FUNC:AVERage:COUNt                                   #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNC:BUS:CLOCk                                       #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNC:BUS:SLOPe                                       #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNC:BUS:YINCrement                                  #0218  SET 41312370  GET 413123B0  P1_Float64
FUNC:BUS:YORigin                                     #0217  SET 413122F4  GET 41312334  P1_Float64
FUNC:BUS:YUNits                                      #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNC:CLEar                                           #0185  SET 41311CF8
FUNC:DISPlay                                         #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNC:DMODe                                           #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNC:FFT:BSIZe                                       #0201                GET 41311EF0
FUNC:FFT:CENTer                                      #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNC:FFT:DETection:POINts                            #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNC:FFT:DETection:TYPE                              #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNC:FFT:FREQuency:STARt                             #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC:FFT:FREQuency:STOP                              #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC:FFT:GATE                                        #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNC:FFT:PHASe:REFerence                             #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNC:FFT:RBWidth                                     #0202                GET 41311F04
FUNC:FFT:READ1                                       #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC:FFT:READ2                                       #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC:FFT:READOUT1                                    #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNC:FFT:READOUT2                                    #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNC:FFT:SPAN                                        #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNC:FFT:SRATe                                       #0200                GET 41311EDC
FUNC:FFT:VTYPe                                       #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNC:FFT:WINDow                                      #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNC:FREQuency:HIGHpass                              #0209  SET 41312078  GET 413120B8  P1_Float64
FUNC:FREQuency:LOWPass                               #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNC:FREQuency:STARt                                 #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNC:FREQuency:STOP                                  #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNC:GOFT:OPERation                                  #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNC:GOFT:SOUR1                                      #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC:GOFT:SOUR2                                      #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC:GOFT:SOURCE1                                    #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNC:GOFT:SOURCE2                                    #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNC:INTegrate:IOFFset                               #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNC:LINear:GAIN                                     #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNC:LINear:OFFSet                                   #0216  SET 41312278  GET 413122B8  P1_Float64
FUNC:MLOG:CLEar                                      #0224  SET 41312658
FUNC:MLOG:LENGth                                     #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNC:MLOG:NMEasurement                               #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNC:MLOG:TMINimum                                   #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNC:OFFSet                                          #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC:OPERation                                       #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNC:RANGe                                           #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNC:REFerence                                       #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNC:SCALe                                           #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNC:SETup                                           #0181                GET 41311C78
FUNC:SMOoth:POINts                                   #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNC:SOUR                                            #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC:SOUR1                                           #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC:SOUR2                                           #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC:SOURCE                                          #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNC:SOURCE1                                         #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNC:SOURCE2                                         #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNC:TRENd:MEASurement                               #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNC:TRENd:NMEasurement                              #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNC:VIEW                                            #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION                                             #0181                GET 41311C78
FUNCTION1                                            #0181                GET 41311C78               <0>
FUNCTION1:AUToscale                                  #0189  SET 41311D74
FUNCTION1:AVERage:COUNt                              #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNCTION1:BUS:CLOCk                                  #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNCTION1:BUS:SLOPe                                  #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNCTION1:BUS:YINCrement                             #0218  SET 41312370  GET 413123B0  P1_Float64
FUNCTION1:BUS:YORigin                                #0217  SET 413122F4  GET 41312334  P1_Float64
FUNCTION1:BUS:YUNits                                 #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNCTION1:CLEar                                      #0185  SET 41311CF8
FUNCTION1:DISPlay                                    #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION1:DMODe                                      #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNCTION1:FFT:BSIZe                                  #0201                GET 41311EF0
FUNCTION1:FFT:CENTer                                 #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNCTION1:FFT:DETection:POINts                       #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNCTION1:FFT:DETection:TYPE                         #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNCTION1:FFT:FREQuency:STARt                        #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION1:FFT:FREQuency:STOP                         #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION1:FFT:GATE                                   #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNCTION1:FFT:PHASe:REFerence                        #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNCTION1:FFT:RBWidth                                #0202                GET 41311F04
FUNCTION1:FFT:READ1                                  #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION1:FFT:READ2                                  #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION1:FFT:READOUT1                               #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION1:FFT:READOUT2                               #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION1:FFT:SPAN                                   #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNCTION1:FFT:SRATe                                  #0200                GET 41311EDC
FUNCTION1:FFT:VTYPe                                  #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNCTION1:FFT:WINDow                                 #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNCTION1:FREQuency:HIGHpass                         #0209  SET 41312078  GET 413120B8  P1_Float64
FUNCTION1:FREQuency:LOWPass                          #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNCTION1:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION1:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION1:GOFT:OPERation                             #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNCTION1:GOFT:SOUR1                                 #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION1:GOFT:SOUR2                                 #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION1:GOFT:SOURCE1                               #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION1:GOFT:SOURCE2                               #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION1:INTegrate:IOFFset                          #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNCTION1:LINear:GAIN                                #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNCTION1:LINear:OFFSet                              #0216  SET 41312278  GET 413122B8  P1_Float64
FUNCTION1:MLOG:CLEar                                 #0224  SET 41312658
FUNCTION1:MLOG:LENGth                                #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNCTION1:MLOG:NMEasurement                          #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNCTION1:MLOG:TMINimum                              #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNCTION1:OFFSet                                     #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION1:OPERation                                  #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNCTION1:RANGe                                      #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNCTION1:REFerence                                  #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION1:SCALe                                      #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNCTION1:SETup                                      #0181                GET 41311C78
FUNCTION1:SMOoth:POINts                              #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNCTION1:SOUR                                       #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION1:SOUR1                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION1:SOUR2                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION1:SOURCE                                     #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION1:SOURCE1                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION1:SOURCE2                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION1:TRENd:MEASurement                          #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNCTION1:TRENd:NMEasurement                         #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNCTION1:VIEW                                       #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION2                                            #0181                GET 41311C78               <1>
FUNCTION2:AUToscale                                  #0189  SET 41311D74
FUNCTION2:AVERage:COUNt                              #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNCTION2:BUS:CLOCk                                  #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNCTION2:BUS:SLOPe                                  #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNCTION2:BUS:YINCrement                             #0218  SET 41312370  GET 413123B0  P1_Float64
FUNCTION2:BUS:YORigin                                #0217  SET 413122F4  GET 41312334  P1_Float64
FUNCTION2:BUS:YUNits                                 #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNCTION2:CLEar                                      #0185  SET 41311CF8
FUNCTION2:DISPlay                                    #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION2:DMODe                                      #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNCTION2:FFT:BSIZe                                  #0201                GET 41311EF0
FUNCTION2:FFT:CENTer                                 #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNCTION2:FFT:DETection:POINts                       #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNCTION2:FFT:DETection:TYPE                         #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNCTION2:FFT:FREQuency:STARt                        #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION2:FFT:FREQuency:STOP                         #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION2:FFT:GATE                                   #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNCTION2:FFT:PHASe:REFerence                        #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNCTION2:FFT:RBWidth                                #0202                GET 41311F04
FUNCTION2:FFT:READ1                                  #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION2:FFT:READ2                                  #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION2:FFT:READOUT1                               #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION2:FFT:READOUT2                               #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION2:FFT:SPAN                                   #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNCTION2:FFT:SRATe                                  #0200                GET 41311EDC
FUNCTION2:FFT:VTYPe                                  #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNCTION2:FFT:WINDow                                 #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNCTION2:FREQuency:HIGHpass                         #0209  SET 41312078  GET 413120B8  P1_Float64
FUNCTION2:FREQuency:LOWPass                          #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNCTION2:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION2:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION2:GOFT:OPERation                             #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNCTION2:GOFT:SOUR1                                 #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION2:GOFT:SOUR2                                 #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION2:GOFT:SOURCE1                               #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION2:GOFT:SOURCE2                               #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION2:INTegrate:IOFFset                          #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNCTION2:LINear:GAIN                                #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNCTION2:LINear:OFFSet                              #0216  SET 41312278  GET 413122B8  P1_Float64
FUNCTION2:MLOG:CLEar                                 #0224  SET 41312658
FUNCTION2:MLOG:LENGth                                #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNCTION2:MLOG:NMEasurement                          #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNCTION2:MLOG:TMINimum                              #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNCTION2:OFFSet                                     #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION2:OPERation                                  #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNCTION2:RANGe                                      #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNCTION2:REFerence                                  #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION2:SCALe                                      #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNCTION2:SETup                                      #0181                GET 41311C78
FUNCTION2:SMOoth:POINts                              #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNCTION2:SOUR                                       #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION2:SOUR1                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION2:SOUR2                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION2:SOURCE                                     #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION2:SOURCE1                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION2:SOURCE2                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION2:TRENd:MEASurement                          #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNCTION2:TRENd:NMEasurement                         #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNCTION2:VIEW                                       #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION3                                            #0181                GET 41311C78               <2>
FUNCTION3:AUToscale                                  #0189  SET 41311D74
FUNCTION3:AVERage:COUNt                              #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNCTION3:BUS:CLOCk                                  #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNCTION3:BUS:SLOPe                                  #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNCTION3:BUS:YINCrement                             #0218  SET 41312370  GET 413123B0  P1_Float64
FUNCTION3:BUS:YORigin                                #0217  SET 413122F4  GET 41312334  P1_Float64
FUNCTION3:BUS:YUNits                                 #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNCTION3:CLEar                                      #0185  SET 41311CF8
FUNCTION3:DISPlay                                    #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION3:DMODe                                      #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNCTION3:FFT:BSIZe                                  #0201                GET 41311EF0
FUNCTION3:FFT:CENTer                                 #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNCTION3:FFT:DETection:POINts                       #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNCTION3:FFT:DETection:TYPE                         #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNCTION3:FFT:FREQuency:STARt                        #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION3:FFT:FREQuency:STOP                         #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION3:FFT:GATE                                   #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNCTION3:FFT:PHASe:REFerence                        #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNCTION3:FFT:RBWidth                                #0202                GET 41311F04
FUNCTION3:FFT:READ1                                  #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION3:FFT:READ2                                  #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION3:FFT:READOUT1                               #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION3:FFT:READOUT2                               #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION3:FFT:SPAN                                   #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNCTION3:FFT:SRATe                                  #0200                GET 41311EDC
FUNCTION3:FFT:VTYPe                                  #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNCTION3:FFT:WINDow                                 #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNCTION3:FREQuency:HIGHpass                         #0209  SET 41312078  GET 413120B8  P1_Float64
FUNCTION3:FREQuency:LOWPass                          #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNCTION3:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION3:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION3:GOFT:OPERation                             #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNCTION3:GOFT:SOUR1                                 #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION3:GOFT:SOUR2                                 #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION3:GOFT:SOURCE1                               #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION3:GOFT:SOURCE2                               #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION3:INTegrate:IOFFset                          #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNCTION3:LINear:GAIN                                #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNCTION3:LINear:OFFSet                              #0216  SET 41312278  GET 413122B8  P1_Float64
FUNCTION3:MLOG:CLEar                                 #0224  SET 41312658
FUNCTION3:MLOG:LENGth                                #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNCTION3:MLOG:NMEasurement                          #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNCTION3:MLOG:TMINimum                              #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNCTION3:OFFSet                                     #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION3:OPERation                                  #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNCTION3:RANGe                                      #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNCTION3:REFerence                                  #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION3:SCALe                                      #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNCTION3:SETup                                      #0181                GET 41311C78
FUNCTION3:SMOoth:POINts                              #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNCTION3:SOUR                                       #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION3:SOUR1                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION3:SOUR2                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION3:SOURCE                                     #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION3:SOURCE1                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION3:SOURCE2                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION3:TRENd:MEASurement                          #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNCTION3:TRENd:NMEasurement                         #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNCTION3:VIEW                                       #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION4                                            #0181                GET 41311C78               <3>
FUNCTION4:AUToscale                                  #0189  SET 41311D74
FUNCTION4:AVERage:COUNt                              #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNCTION4:BUS:CLOCk                                  #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNCTION4:BUS:SLOPe                                  #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNCTION4:BUS:YINCrement                             #0218  SET 41312370  GET 413123B0  P1_Float64
FUNCTION4:BUS:YORigin                                #0217  SET 413122F4  GET 41312334  P1_Float64
FUNCTION4:BUS:YUNits                                 #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNCTION4:CLEar                                      #0185  SET 41311CF8
FUNCTION4:DISPlay                                    #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION4:DMODe                                      #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNCTION4:FFT:BSIZe                                  #0201                GET 41311EF0
FUNCTION4:FFT:CENTer                                 #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNCTION4:FFT:DETection:POINts                       #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNCTION4:FFT:DETection:TYPE                         #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNCTION4:FFT:FREQuency:STARt                        #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION4:FFT:FREQuency:STOP                         #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION4:FFT:GATE                                   #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNCTION4:FFT:PHASe:REFerence                        #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNCTION4:FFT:RBWidth                                #0202                GET 41311F04
FUNCTION4:FFT:READ1                                  #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION4:FFT:READ2                                  #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION4:FFT:READOUT1                               #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION4:FFT:READOUT2                               #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION4:FFT:SPAN                                   #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNCTION4:FFT:SRATe                                  #0200                GET 41311EDC
FUNCTION4:FFT:VTYPe                                  #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNCTION4:FFT:WINDow                                 #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNCTION4:FREQuency:HIGHpass                         #0209  SET 41312078  GET 413120B8  P1_Float64
FUNCTION4:FREQuency:LOWPass                          #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNCTION4:FREQuency:STARt                            #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION4:FREQuency:STOP                             #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION4:GOFT:OPERation                             #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNCTION4:GOFT:SOUR1                                 #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION4:GOFT:SOUR2                                 #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION4:GOFT:SOURCE1                               #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION4:GOFT:SOURCE2                               #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION4:INTegrate:IOFFset                          #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNCTION4:LINear:GAIN                                #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNCTION4:LINear:OFFSet                              #0216  SET 41312278  GET 413122B8  P1_Float64
FUNCTION4:MLOG:CLEar                                 #0224  SET 41312658
FUNCTION4:MLOG:LENGth                                #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNCTION4:MLOG:NMEasurement                          #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNCTION4:MLOG:TMINimum                              #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNCTION4:OFFSet                                     #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION4:OPERation                                  #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNCTION4:RANGe                                      #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNCTION4:REFerence                                  #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION4:SCALe                                      #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNCTION4:SETup                                      #0181                GET 41311C78
FUNCTION4:SMOoth:POINts                              #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNCTION4:SOUR                                       #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION4:SOUR1                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION4:SOUR2                                      #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION4:SOURCE                                     #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION4:SOURCE1                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION4:SOURCE2                                    #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION4:TRENd:MEASurement                          #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNCTION4:TRENd:NMEasurement                         #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNCTION4:VIEW                                       #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION:AUToscale                                   #0189  SET 41311D74
FUNCTION:AVERage:COUNt                               #0222  SET 41312560  GET 413125A0  P0_42B1EC44
FUNCTION:BUS:CLOCk                                   #0220  SET 41312468  GET 413124A8  P0_42B1E25C
FUNCTION:BUS:SLOPe                                   #0221  SET 413124E4  GET 41312524  P0_42B1D3B4
FUNCTION:BUS:YINCrement                              #0218  SET 41312370  GET 413123B0  P1_Float64
FUNCTION:BUS:YORigin                                 #0217  SET 413122F4  GET 41312334  P1_Float64
FUNCTION:BUS:YUNits                                  #0219  SET 413123EC  GET 4131242C  P0_42B1E27C
FUNCTION:CLEar                                       #0185  SET 41311CF8
FUNCTION:DISPlay                                     #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
FUNCTION:DMODe                                       #0190  SET 41311D84  GET 41311D94  P0_42B1E508
FUNCTION:FFT:BSIZe                                   #0201                GET 41311EF0
FUNCTION:FFT:CENTer                                  #0195  SET 41311E28  GET 41311E38  P1_Float64
FUNCTION:FFT:DETection:POINts                        #0207  SET 41311FA8  GET 41311FB8  P0_42B1EC44
FUNCTION:FFT:DETection:TYPE                          #0206  SET 41311F84  GET 41311F94  P0_42B1E4D4
FUNCTION:FFT:FREQuency:STARt                         #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION:FFT:FREQuency:STOP                          #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION:FFT:GATE                                    #0199  SET 41311EB8  GET 41311EC8  P0_42B1E0F4
FUNCTION:FFT:PHASe:REFerence                         #0205  SET 41311F60  GET 41311F70  P0_42B1E0E0
FUNCTION:FFT:RBWidth                                 #0202                GET 41311F04
FUNCTION:FFT:READ1                                   #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION:FFT:READ2                                   #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION:FFT:READOUT1                                #0203  SET 41311F18  GET 41311F28  P0_42B1E4CC
FUNCTION:FFT:READOUT2                                #0204  SET 41311F3C  GET 41311F4C  P0_42B1E4CC
FUNCTION:FFT:SPAN                                    #0196  SET 41311E4C  GET 41311E5C  P1_Float64
FUNCTION:FFT:SRATe                                   #0200                GET 41311EDC
FUNCTION:FFT:VTYPe                                   #0197  SET 41311E70  GET 41311E80  P0_42B1E4E4
FUNCTION:FFT:WINDow                                  #0198  SET 41311E94  GET 41311EA4  P0_42B1E538
FUNCTION:FREQuency:HIGHpass                          #0209  SET 41312078  GET 413120B8  P1_Float64
FUNCTION:FREQuency:LOWPass                           #0208  SET 41311FFC  GET 4131203C  P1_Float64
FUNCTION:FREQuency:STARt                             #0210  SET 413120C4  GET 413120D4  P1_Float64
FUNCTION:FREQuency:STOP                              #0211  SET 413120E8  GET 413120F8  P1_Float64
FUNCTION:GOFT:OPERation                              #0192  SET 41311DC8  GET 41311DD8  P0_42B1E55C
FUNCTION:GOFT:SOUR1                                  #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION:GOFT:SOUR2                                  #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION:GOFT:SOURCE1                                #0193  SET 41311DE8  GET 41311DF8  P0_42B1AB64
FUNCTION:GOFT:SOURCE2                                #0194  SET 41311E08  GET 41311E18  P0_42B1AB64
FUNCTION:INTegrate:IOFFset                           #0214  SET 413121A8  GET 413121B8  P1_Float64
FUNCTION:LINear:GAIN                                 #0215  SET 413121FC  GET 4131223C  P1_Float64
FUNCTION:LINear:OFFSet                               #0216  SET 41312278  GET 413122B8  P1_Float64
FUNCTION:MLOG:CLEar                                  #0224  SET 41312658
FUNCTION:MLOG:LENGth                                 #0225  SET 41312690  GET 413126D0  P0_42B1EC44
FUNCTION:MLOG:NMEasurement                           #0227  SET 41312788  GET 413127C8  P0_42B1DFF0
FUNCTION:MLOG:TMINimum                               #0226  SET 4131270C  GET 4131274C  P1_Float64
FUNCTION:OFFSet                                      #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION:OPERation                                   #0184  SET 41311CD4  GET 41311CE4  P0_42B1E678
FUNCTION:RANGe                                       #0186  SET 41311D08  GET 41311D1C  P0_42B1EC44
FUNCTION:REFerence                                   #0183  SET 41311CB0  GET 41311CC0  P1_Float64
FUNCTION:SCALe                                       #0187  SET 41311D30  GET 41311D40  P1_Float64
FUNCTION:SETup                                       #0181                GET 41311C78
FUNCTION:SMOoth:POINts                               #0223  SET 413125DC  GET 4131261C  P0_42B1EC44
FUNCTION:SOUR                                        #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION:SOUR1                                       #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION:SOUR2                                       #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION:SOURCE                                      #0191  SET 41311DA8  GET 41311DB8  P0_42B1E4AC
FUNCTION:SOURCE1                                     #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <0>
FUNCTION:SOURCE2                                     #0188  SET 41311D54  GET 41311D64  P0_42B1E414  <1>
FUNCTION:TRENd:MEASurement                           #0212  SET 4131210C  GET 4131211C  P0_42B1E31C
FUNCTION:TRENd:NMEasurement                          #0213  SET 4131215C  GET 4131219C  P0_42B1DFF0
FUNCTION:VIEW                                        #0182  SET 41311C8C  GET 41311C9C  P1_BoolNrf
HARD:ACTIVeprinter                                   #0229  SET 413127EC  GET 41312814  P1_Int32
HARD:APRinter                                        #0229  SET 413127EC  GET 41312814  P1_Int32
HARD:AREA                                            #0230  SET 41312820  GET 41312830  P0_42B1CB20
HARD:DESTination                                     #0245  SET 413129B0  GET 413129BC  P0_42B1E0C8
HARD:FACTors                                         #0231  SET 41312844  GET 41312854  P1_BoolNrf
HARD:FFEed                                           #0232  SET 41312868  GET 41312878  P1_BoolNrf
HARD:FILename                                        #0450  SET 41316124  GET 41316130  P1_String
HARD:GRAYscale                                       #0246  SET 413129C8  GET 413129D4  P1_BoolNrf
HARD:IGColors                                        #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HARD:INKSaver                                        #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HARD:LAYout                                          #0234  SET 413128B0  GET 413128C0  P0_42B1E084
HARD:NETWork:ADDRess                                 #0241  SET 4131295C  GET 41312968  P1_String
HARD:NETWork:APPLy                                   #0242  SET 41312974
HARD:NETWork:DOMain                                  #0238  SET 41312920  GET 4131292C  P1_String
HARD:NETWork:PASSword                                #0240  SET 41312950                P1_String
HARD:NETWork:SLOT                                    #0237  SET 41312908  GET 41312914  P0_42B1E060
HARD:NETWork:USERname                                #0239  SET 41312938  GET 41312944  P1_String
HARD:PALette                                         #0235  SET 413128D4  GET 413128E4  P0_42B1CA94
HARD:PRIN:LIST                                       #0247                GET 413129E0
HARD:PRINT:LIST                                      #0247                GET 413129E0
HARD:PRINTER:LIST                                    #0247                GET 413129E0
HARD:SDUMp:DATa                                      #0244                GET 41312990
HARD:SDUMp:FORMat                                    #0243  SET 41312978  GET 41312984  P0_42B1E0A4
HARD:SETup                                           #0228                GET 413127D4
HARD:STARt                                           #0236  SET 413128F8
HARDC:ACTIVeprinter                                  #0229  SET 413127EC  GET 41312814  P1_Int32
HARDC:APRinter                                       #0229  SET 413127EC  GET 41312814  P1_Int32
HARDC:AREA                                           #0230  SET 41312820  GET 41312830  P0_42B1CB20
HARDC:DESTination                                    #0245  SET 413129B0  GET 413129BC  P0_42B1E0C8
HARDC:FACTors                                        #0231  SET 41312844  GET 41312854  P1_BoolNrf
HARDC:FFEed                                          #0232  SET 41312868  GET 41312878  P1_BoolNrf
HARDC:FILename                                       #0450  SET 41316124  GET 41316130  P1_String
HARDC:GRAYscale                                      #0246  SET 413129C8  GET 413129D4  P1_BoolNrf
HARDC:IGColors                                       #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HARDC:INKSaver                                       #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HARDC:LAYout                                         #0234  SET 413128B0  GET 413128C0  P0_42B1E084
HARDC:NETWork:ADDRess                                #0241  SET 4131295C  GET 41312968  P1_String
HARDC:NETWork:APPLy                                  #0242  SET 41312974
HARDC:NETWork:DOMain                                 #0238  SET 41312920  GET 4131292C  P1_String
HARDC:NETWork:PASSword                               #0240  SET 41312950                P1_String
HARDC:NETWork:SLOT                                   #0237  SET 41312908  GET 41312914  P0_42B1E060
HARDC:NETWork:USERname                               #0239  SET 41312938  GET 41312944  P1_String
HARDC:PALette                                        #0235  SET 413128D4  GET 413128E4  P0_42B1CA94
HARDC:PRIN:LIST                                      #0247                GET 413129E0
HARDC:PRINT:LIST                                     #0247                GET 413129E0
HARDC:PRINTER:LIST                                   #0247                GET 413129E0
HARDC:SDUMp:DATa                                     #0244                GET 41312990
HARDC:SDUMp:FORMat                                   #0243  SET 41312978  GET 41312984  P0_42B1E0A4
HARDC:SETup                                          #0228                GET 413127D4
HARDC:STARt                                          #0236  SET 413128F8
HARDCOPY:ACTIVeprinter                               #0229  SET 413127EC  GET 41312814  P1_Int32
HARDCOPY:APRinter                                    #0229  SET 413127EC  GET 41312814  P1_Int32
HARDCOPY:AREA                                        #0230  SET 41312820  GET 41312830  P0_42B1CB20
HARDCOPY:DESTination                                 #0245  SET 413129B0  GET 413129BC  P0_42B1E0C8
HARDCOPY:FACTors                                     #0231  SET 41312844  GET 41312854  P1_BoolNrf
HARDCOPY:FFEed                                       #0232  SET 41312868  GET 41312878  P1_BoolNrf
HARDCOPY:FILename                                    #0450  SET 41316124  GET 41316130  P1_String
HARDCOPY:GRAYscale                                   #0246  SET 413129C8  GET 413129D4  P1_BoolNrf
HARDCOPY:IGColors                                    #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HARDCOPY:INKSaver                                    #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HARDCOPY:LAYout                                      #0234  SET 413128B0  GET 413128C0  P0_42B1E084
HARDCOPY:NETWork:ADDRess                             #0241  SET 4131295C  GET 41312968  P1_String
HARDCOPY:NETWork:APPLy                               #0242  SET 41312974
HARDCOPY:NETWork:DOMain                              #0238  SET 41312920  GET 4131292C  P1_String
HARDCOPY:NETWork:PASSword                            #0240  SET 41312950                P1_String
HARDCOPY:NETWork:SLOT                                #0237  SET 41312908  GET 41312914  P0_42B1E060
HARDCOPY:NETWork:USERname                            #0239  SET 41312938  GET 41312944  P1_String
HARDCOPY:PALette                                     #0235  SET 413128D4  GET 413128E4  P0_42B1CA94
HARDCOPY:PRIN:LIST                                   #0247                GET 413129E0
HARDCOPY:PRINT:LIST                                  #0247                GET 413129E0
HARDCOPY:PRINTER:LIST                                #0247                GET 413129E0
HARDCOPY:SDUMp:DATa                                  #0244                GET 41312990
HARDCOPY:SDUMp:FORMat                                #0243  SET 41312978  GET 41312984  P0_42B1E0A4
HARDCOPY:SETup                                       #0228                GET 413127D4
HARDCOPY:STARt                                       #0236  SET 413128F8
HCOPY:ACTIVeprinter                                  #0229  SET 413127EC  GET 41312814  P1_Int32
HCOPY:APRinter                                       #0229  SET 413127EC  GET 41312814  P1_Int32
HCOPY:AREA                                           #0230  SET 41312820  GET 41312830  P0_42B1CB20
HCOPY:DESTination                                    #0245  SET 413129B0  GET 413129BC  P0_42B1E0C8
HCOPY:FACTors                                        #0231  SET 41312844  GET 41312854  P1_BoolNrf
HCOPY:FFEed                                          #0232  SET 41312868  GET 41312878  P1_BoolNrf
HCOPY:FILename                                       #0450  SET 41316124  GET 41316130  P1_String
HCOPY:GRAYscale                                      #0246  SET 413129C8  GET 413129D4  P1_BoolNrf
HCOPY:IGColors                                       #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HCOPY:INKSaver                                       #0233  SET 4131288C  GET 4131289C  P1_BoolNrf
HCOPY:LAYout                                         #0234  SET 413128B0  GET 413128C0  P0_42B1E084
HCOPY:NETWork:ADDRess                                #0241  SET 4131295C  GET 41312968  P1_String
HCOPY:NETWork:APPLy                                  #0242  SET 41312974
HCOPY:NETWork:DOMain                                 #0238  SET 41312920  GET 4131292C  P1_String
HCOPY:NETWork:PASSword                               #0240  SET 41312950                P1_String
HCOPY:NETWork:SLOT                                   #0237  SET 41312908  GET 41312914  P0_42B1E060
HCOPY:NETWork:USERname                               #0239  SET 41312938  GET 41312944  P1_String
HCOPY:PALette                                        #0235  SET 413128D4  GET 413128E4  P0_42B1CA94
HCOPY:PRIN:LIST                                      #0247                GET 413129E0
HCOPY:PRINT:LIST                                     #0247                GET 413129E0
HCOPY:PRINTER:LIST                                   #0247                GET 413129E0
HCOPY:SDUMp:DATa                                     #0244                GET 41312990
HCOPY:SDUMp:FORMat                                   #0243  SET 41312978  GET 41312984  P0_42B1E0A4
HCOPY:SETup                                          #0228                GET 413127D4
HCOPY:STARt                                          #0236  SET 413128F8
HDR                                                  #1085  SET 4131F7B4  GET 4131F7A4  P1_BoolNrf
HEADer                                               #1085  SET 4131F7B4  GET 4131F7A4  P1_BoolNrf
HIST1:AXIS                                           #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HIST1:DISPlay                                        #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HIST1:MEASurement                                    #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HIST1:MODE                                           #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HIST1:RESet                                          #0255  SET 41312AD0
HIST1:SETup                                          #0248                GET 413129EC
HIST1:SIZE                                           #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HIST1:TYPE                                           #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HIST1:WINDow:BLIMit                                  #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HIST1:WINDow:LLIMit                                  #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HIST1:WINDow:RLIMit                                  #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HIST1:WINDow:SOURce                                  #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HIST1:WINDow:TLIMit                                  #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HIST2:AXIS                                           #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HIST2:DISPlay                                        #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HIST2:MEASurement                                    #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HIST2:MODE                                           #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HIST2:RESet                                          #0255  SET 41312AD0
HIST2:SETup                                          #0248                GET 413129EC
HIST2:SIZE                                           #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HIST2:TYPE                                           #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HIST2:WINDow:BLIMit                                  #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HIST2:WINDow:LLIMit                                  #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HIST2:WINDow:RLIMit                                  #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HIST2:WINDow:SOURce                                  #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HIST2:WINDow:TLIMit                                  #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HIST3:AXIS                                           #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HIST3:DISPlay                                        #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HIST3:MEASurement                                    #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HIST3:MODE                                           #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HIST3:RESet                                          #0255  SET 41312AD0
HIST3:SETup                                          #0248                GET 413129EC
HIST3:SIZE                                           #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HIST3:TYPE                                           #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HIST3:WINDow:BLIMit                                  #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HIST3:WINDow:LLIMit                                  #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HIST3:WINDow:RLIMit                                  #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HIST3:WINDow:SOURce                                  #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HIST3:WINDow:TLIMit                                  #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HIST4:AXIS                                           #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HIST4:DISPlay                                        #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HIST4:MEASurement                                    #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HIST4:MODE                                           #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HIST4:RESet                                          #0255  SET 41312AD0
HIST4:SETup                                          #0248                GET 413129EC
HIST4:SIZE                                           #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HIST4:TYPE                                           #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HIST4:WINDow:BLIMit                                  #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HIST4:WINDow:LLIMit                                  #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HIST4:WINDow:RLIMit                                  #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HIST4:WINDow:SOURce                                  #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HIST4:WINDow:TLIMit                                  #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HIST:AXIS                                            #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HIST:DISPlay                                         #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HIST:MEASurement                                     #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HIST:MODE                                            #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HIST:RESet                                           #0255  SET 41312AD0
HIST:SETup                                           #0248                GET 413129EC
HIST:SIZE                                            #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HIST:TYPE                                            #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HIST:WINDow:BLIMit                                   #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HIST:WINDow:LLIMit                                   #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HIST:WINDow:RLIMit                                   #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HIST:WINDow:SOURce                                   #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HIST:WINDow:TLIMit                                   #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HISTOGRAM1:AXIS                                      #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HISTOGRAM1:DISPlay                                   #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HISTOGRAM1:MEASurement                               #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HISTOGRAM1:MODE                                      #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HISTOGRAM1:RESet                                     #0255  SET 41312AD0
HISTOGRAM1:SETup                                     #0248                GET 413129EC
HISTOGRAM1:SIZE                                      #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HISTOGRAM1:TYPE                                      #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HISTOGRAM1:WINDow:BLIMit                             #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HISTOGRAM1:WINDow:LLIMit                             #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HISTOGRAM1:WINDow:RLIMit                             #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HISTOGRAM1:WINDow:SOURce                             #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HISTOGRAM1:WINDow:TLIMit                             #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HISTOGRAM2:AXIS                                      #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HISTOGRAM2:DISPlay                                   #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HISTOGRAM2:MEASurement                               #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HISTOGRAM2:MODE                                      #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HISTOGRAM2:RESet                                     #0255  SET 41312AD0
HISTOGRAM2:SETup                                     #0248                GET 413129EC
HISTOGRAM2:SIZE                                      #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HISTOGRAM2:TYPE                                      #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HISTOGRAM2:WINDow:BLIMit                             #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HISTOGRAM2:WINDow:LLIMit                             #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HISTOGRAM2:WINDow:RLIMit                             #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HISTOGRAM2:WINDow:SOURce                             #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HISTOGRAM2:WINDow:TLIMit                             #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HISTOGRAM3:AXIS                                      #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HISTOGRAM3:DISPlay                                   #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HISTOGRAM3:MEASurement                               #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HISTOGRAM3:MODE                                      #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HISTOGRAM3:RESet                                     #0255  SET 41312AD0
HISTOGRAM3:SETup                                     #0248                GET 413129EC
HISTOGRAM3:SIZE                                      #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HISTOGRAM3:TYPE                                      #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HISTOGRAM3:WINDow:BLIMit                             #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HISTOGRAM3:WINDow:LLIMit                             #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HISTOGRAM3:WINDow:RLIMit                             #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HISTOGRAM3:WINDow:SOURce                             #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HISTOGRAM3:WINDow:TLIMit                             #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HISTOGRAM4:AXIS                                      #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HISTOGRAM4:DISPlay                                   #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HISTOGRAM4:MEASurement                               #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HISTOGRAM4:MODE                                      #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HISTOGRAM4:RESet                                     #0255  SET 41312AD0
HISTOGRAM4:SETup                                     #0248                GET 413129EC
HISTOGRAM4:SIZE                                      #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HISTOGRAM4:TYPE                                      #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HISTOGRAM4:WINDow:BLIMit                             #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HISTOGRAM4:WINDow:LLIMit                             #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HISTOGRAM4:WINDow:RLIMit                             #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HISTOGRAM4:WINDow:SOURce                             #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HISTOGRAM4:WINDow:TLIMit                             #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HISTOGRAM:AXIS                                       #0251  SET 41312A48  GET 41312A58  P0_42B1E028
HISTOGRAM:DISPlay                                    #0249  SET 41312A00  GET 41312A10  P1_BoolNrf
HISTOGRAM:MEASurement                                #0253  SET 41312A88  GET 41312A98  P0_42B1DFF0
HISTOGRAM:MODE                                       #0252  SET 41312A68  GET 41312A78  P0_42B1E048
HISTOGRAM:RESet                                      #0255  SET 41312AD0
HISTOGRAM:SETup                                      #0248                GET 413129EC
HISTOGRAM:SIZE                                       #0254  SET 41312AAC  GET 41312ABC  P0_42B1EC44
HISTOGRAM:TYPE                                       #0250  SET 41312A24  GET 41312A34  P0_42B1E010
HISTOGRAM:WINDow:BLIMit                              #0256  SET 41312AE0  GET 41312AF0  P0_42B1EC44
HISTOGRAM:WINDow:LLIMit                              #0258  SET 41312B28  GET 41312B38  P0_42B1EC44
HISTOGRAM:WINDow:RLIMit                              #0259  SET 41312B4C  GET 41312B5C  P0_42B1EC44
HISTOGRAM:WINDow:SOURce                              #0260  SET 41312B70  GET 41312B80  P0_42B1DF90
HISTOGRAM:WINDow:TLIMit                              #0257  SET 41312B04  GET 41312B14  P0_42B1EC44
HORizontal:DELay                                     #1053                GET 4131F4CC
HORizontal:DELay:STATE                               #1054  SET 4131F4D8  GET 4131F4E4  P1_BoolNrf
HORizontal:DELay:TIMe                                #1055  SET 4131F4F0  GET 4131F500  P0_42B1EC44
HORizontal:MAIn:SCAle                                #1056  SET 4131F50C  GET 4131F51C  P0_42B1EC44
HORizontal:MAIn:SECdiv                               #1056  SET 4131F50C  GET 4131F51C  P0_42B1EC44
HORizontal:POSition                                  #0914  SET 4131D690  GET 4131D6A0  P1_Float64
HORizontal:RECORDLength                              #1057  SET 4131FF08  GET 4131F528  P0_42B1EC44
HORizontal:RESOlution                                #1058  SET 4131F534  GET 4131F540  P0_42B1A2E8
HORizontal:SCAle                                     #1056  SET 4131F50C  GET 4131F51C  P0_42B1EC44
HORizontal:SECdiv                                    #1056  SET 4131F50C  GET 4131F51C  P0_42B1EC44
HORizontal:TRIGger:POSition                          #1059  SET 4131F54C  GET 4131F55C  P0_42B1EC44
HWERegister:CONDition                                #0419                GET 41315A6C
HWERegister:EVENt                                    #0418                GET 41315A58
HWEenable                                            #0417  SET 41315A30  GET 41315A44  P1_Int16
ID                                                   #1041                GET 4130FE48
IDN                                                  #0003                GET 4130FE48
JITTer:HISTogram                                     #0264  SET 41312CC4  GET 41312CD0  P1_BoolNrf
JITTer:HISTogram:APPLy                               #0263  SET 41312CBC
JITTer:MEASurement                                   #0262  SET 41312C40  GET 41312C80  P0_42B1DE54
JITTer:SPECtrum                                      #0273  SET 41312ED0  GET 41312EDC  P1_BoolNrf
JITTer:SPECtrum:APPLy                                #0272  SET 41312EC8
JITTer:SPECtrum:HORizontal:POSition                  #0278  SET 413130B0  GET 413130F0  P1_Float64
JITTer:SPECtrum:HORizontal:RANGe                     #0279  SET 4131312C  GET 4131316C  P1_Float64
JITTer:SPECtrum:VERTical:OFFSet                      #0276  SET 41313010  GET 41313050  P1_Float64
JITTer:SPECtrum:VERTical:RANGe                       #0277  SET 4131305C  GET 4131306C  P0_42B1EC44
JITTer:SPECtrum:VERTical:TYPE                        #0275  SET 41312F94  GET 41312FD4  P0_42B1E4E4
JITTer:SPECtrum:WINDow                               #0274  SET 41312F18  GET 41312F58  P0_42B1E538
JITTer:STATe                                         #0261  SET 41312BC4  GET 41312C04  P1_BoolNrf
JITTer:TRENd                                         #0266  SET 41312D14  GET 41312D20  P1_BoolNrf
JITTer:TRENd:APPLy                                   #0265  SET 41312D0C
JITTer:TRENd:SMOoth                                  #0270  SET 41312E04  GET 41312E10  P1_BoolNrf
JITTer:TRENd:SMOoth:APPLy                            #0269  SET 41312DFC
JITTer:TRENd:SMOoth:POINts                           #0271  SET 41312E4C  GET 41312E8C  P0_42B1EC44
JITTer:TRENd:VERTical:OFFSet                         #0267  SET 41312D5C  GET 41312D9C  P1_Float64
JITTer:TRENd:VERTical:RANGe                          #0268  SET 41312DA8  GET 41312DB8  P0_42B1EC44
LANGuage                                             #1042  SET 4131F3C8  GET 4131F3D4  P0_42B1A3FC
LCHAN0_7:DISPlay                                     #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
LCHAN0_7:SETup                                       #0115                GET 41310E44
LCHAN0_7:SIZE                                        #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
LCHAN0_7:THReshold                                   #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
LCHAN8_15:DISPlay                                    #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
LCHAN8_15:SETup                                      #0115                GET 41310E44
LCHAN8_15:SIZE                                       #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
LCHAN8_15:THReshold                                  #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
LISTer:DATA                                          #0157                GET 4131152C
LISTer:DISPlay                                       #0156  SET 413114F8  GET 41311520  P0_42B1E740
LISTer:REFerence                                     #0158  SET 41311560  GET 413115A0  P0_42B1E714
LRN                                                  #0004                GET 4130FE54
LXI:IDENtify:STATe                                   #0907  SET 4131D5BC  GET 4131D5CC  P1_BoolNrf
MARKer:DYDX                                          #0297                GET 413134D0
MARKer:MODE                                          #0289  SET 413133E4  GET 413133F0  P0_42B1DD2C
MARKer:SETup                                         #0288                GET 413133CC
MARKer:X1:DISPlay                                    #0292  SET 4131341C  GET 4131342C  P1_BoolNrf
MARKer:X1:POSition                                   #0296  SET 413134AC  GET 413134C0  P1_Float64   <0>
MARKer:X1Position                                    #0296  SET 413134AC  GET 413134C0  P1_Float64   <0>
MARKer:X1Y1source                                    #0290  SET 413133FC  GET 4131340C  P0_42B1DCF4  <0>
MARKer:X2:DISPlay                                    #0293  SET 41313440  GET 41313450  P1_BoolNrf
MARKer:X2:POSition                                   #0296  SET 413134AC  GET 413134C0  P1_Float64   <1>
MARKer:X2Position                                    #0296  SET 413134AC  GET 413134C0  P1_Float64   <1>
MARKer:X2Y2source                                    #0291  SET 413133FC  GET 4131340C  P0_42B1DCF4  <1>
MARKer:XDELta                                        #0296  SET 413134AC  GET 413134C0               <4>
MARKer:XUNits                                        #0298  SET 413134E4  GET 413134F4  P0_42B1DAE8
MARKer:XUNits:USE                                    #0300  SET 4131352C
MARKer:Y1:DISPlay                                    #0294  SET 41313464  GET 41313474  P1_BoolNrf
MARKer:Y1:POSition                                   #0296  SET 413134AC  GET 413134C0  P1_Float64   <2>
MARKer:Y1Position                                    #0296  SET 413134AC  GET 413134C0  P1_Float64   <2>
MARKer:Y2:DISPlay                                    #0295  SET 41313488  GET 41313498  P1_BoolNrf
MARKer:Y2:POSition                                   #0296  SET 413134AC  GET 413134C0  P1_Float64   <3>
MARKer:Y2Position                                    #0296  SET 413134AC  GET 413134C0  P1_Float64   <3>
MARKer:YDELta                                        #0296  SET 413134AC  GET 413134C0               <5>
MARKer:YUNits                                        #0299  SET 41313508  GET 41313518  P0_42B1DAC4
MARKer:YUNits:USE                                    #0301  SET 4131353C
MATH:HORizontal:POSition                             #1149  SET 4131FDD0  GET 4131FDE0  P0_42B1EC44
MATH:HORizontal:SCALe                                #1148  SET 4131FDB4  GET 4131FDC4  P0_42B1EC44
MATH:HORizontal:UNITs                                #1150  SET 4131FDEC  GET 4131FDF8  P1_String
MATH:SPECTral:MAG                                    #1155  SET 4131FE6C  GET 4131FB0C  P0_42B19DFC
MATH:SPECTral:WINdow                                 #1154  SET 4131FE54  GET 4131FE60  P0_42B19E54
MATH:TYPe                                            #1147  SET 4131FD9C  GET 4131FDA8  P0_42B19E28
MATH:VAR1                                            #1145  SET 4131FD64  GET 4131FD74  P0_42B1EC44
MATH:VAR2                                            #1146  SET 4131FD80  GET 4131FD90  P0_42B1EC44
MATH:VERTical:POSition                               #1152  SET 4131FE20  GET 4131FE30  P0_42B1EC44
MATH:VERTical:SCALe                                  #1151  SET 4131FE04  GET 4131FE14  P0_42B1EC44
MATH:VERTical:UNITs                                  #1153  SET 4131FE3C  GET 4131FE48  P1_String
MEASUrement:IMMed:COUNt                              #1073                GET 4131F6CC
MEASUrement:IMMed:DATa                               #1062                GET 4131F59C
MEASUrement:IMMed:DELay                              #1063                GET 4131F5AC
MEASUrement:IMMed:DELay:DIREction                    #1064  SET 4131F5BC  GET 4131F5CC  P0_42B1A2D0
MEASUrement:IMMed:DELay:EDGE1                        #1065  SET 4131F5DC  GET 4131F5EC  P0_42B1A2BC
MEASUrement:IMMed:DELay:EDGE2                        #1066  SET 4131F5FC  GET 4131F60C  P0_42B1A2BC
MEASUrement:IMMed:MAXimum                            #1074                GET 4131F6DC
MEASUrement:IMMed:MEAN                               #1075                GET 4131F6EC
MEASUrement:IMMed:MINImum                            #1076                GET 4131F6FC
MEASUrement:IMMed:SOURCE1                            #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:IMMed:SOURCE2                            #1068  SET 4131F63C  GET 4131F64C  P0_42B1A450
MEASUrement:IMMed:SOUrce                             #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:IMMed:STATE                              #1069  SET 4131F65C  GET 4131F66C  P1_BoolNrf
MEASUrement:IMMed:STDdev                             #1077                GET 4131F70C
MEASUrement:IMMed:TYPe                               #1070  SET 4131F67C  GET 4131F68C  P0_42B1A2B0
MEASUrement:IMMed:UNIts                              #1071  SET 4131F69C  GET 4131F6AC  P1_String
MEASUrement:IMMed:VALue                              #1072                GET 4131F6BC
MEASUrement:INDICators:STATE                         #1078  SET 4131F71C  GET 4131F728  P0_42B1A1E0
MEASUrement:MEAS1:COUNt                              #1073                GET 4131F6CC
MEASUrement:MEAS1:DATa                               #1062                GET 4131F59C
MEASUrement:MEAS1:DELay                              #1063                GET 4131F5AC
MEASUrement:MEAS1:DELay:DIREction                    #1064  SET 4131F5BC  GET 4131F5CC  P0_42B1A2D0
MEASUrement:MEAS1:DELay:EDGE1                        #1065  SET 4131F5DC  GET 4131F5EC  P0_42B1A2BC
MEASUrement:MEAS1:DELay:EDGE2                        #1066  SET 4131F5FC  GET 4131F60C  P0_42B1A2BC
MEASUrement:MEAS1:MAXimum                            #1074                GET 4131F6DC
MEASUrement:MEAS1:MEAN                               #1075                GET 4131F6EC
MEASUrement:MEAS1:MINImum                            #1076                GET 4131F6FC
MEASUrement:MEAS1:SOURCE1                            #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS1:SOURCE2                            #1068  SET 4131F63C  GET 4131F64C  P0_42B1A450
MEASUrement:MEAS1:SOUrce                             #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS1:STATE                              #1069  SET 4131F65C  GET 4131F66C  P1_BoolNrf
MEASUrement:MEAS1:STDdev                             #1077                GET 4131F70C
MEASUrement:MEAS1:TYPe                               #1070  SET 4131F67C  GET 4131F68C  P0_42B1A2B0
MEASUrement:MEAS1:UNIts                              #1071  SET 4131F69C  GET 4131F6AC  P1_String
MEASUrement:MEAS1:VALue                              #1072                GET 4131F6BC
MEASUrement:MEAS2:COUNt                              #1073                GET 4131F6CC
MEASUrement:MEAS2:DATa                               #1062                GET 4131F59C
MEASUrement:MEAS2:DELay                              #1063                GET 4131F5AC
MEASUrement:MEAS2:DELay:DIREction                    #1064  SET 4131F5BC  GET 4131F5CC  P0_42B1A2D0
MEASUrement:MEAS2:DELay:EDGE1                        #1065  SET 4131F5DC  GET 4131F5EC  P0_42B1A2BC
MEASUrement:MEAS2:DELay:EDGE2                        #1066  SET 4131F5FC  GET 4131F60C  P0_42B1A2BC
MEASUrement:MEAS2:MAXimum                            #1074                GET 4131F6DC
MEASUrement:MEAS2:MEAN                               #1075                GET 4131F6EC
MEASUrement:MEAS2:MINImum                            #1076                GET 4131F6FC
MEASUrement:MEAS2:SOURCE1                            #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS2:SOURCE2                            #1068  SET 4131F63C  GET 4131F64C  P0_42B1A450
MEASUrement:MEAS2:SOUrce                             #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS2:STATE                              #1069  SET 4131F65C  GET 4131F66C  P1_BoolNrf
MEASUrement:MEAS2:STDdev                             #1077                GET 4131F70C
MEASUrement:MEAS2:TYPe                               #1070  SET 4131F67C  GET 4131F68C  P0_42B1A2B0
MEASUrement:MEAS2:UNIts                              #1071  SET 4131F69C  GET 4131F6AC  P1_String
MEASUrement:MEAS2:VALue                              #1072                GET 4131F6BC
MEASUrement:MEAS3:COUNt                              #1073                GET 4131F6CC
MEASUrement:MEAS3:DATa                               #1062                GET 4131F59C
MEASUrement:MEAS3:DELay                              #1063                GET 4131F5AC
MEASUrement:MEAS3:DELay:DIREction                    #1064  SET 4131F5BC  GET 4131F5CC  P0_42B1A2D0
MEASUrement:MEAS3:DELay:EDGE1                        #1065  SET 4131F5DC  GET 4131F5EC  P0_42B1A2BC
MEASUrement:MEAS3:DELay:EDGE2                        #1066  SET 4131F5FC  GET 4131F60C  P0_42B1A2BC
MEASUrement:MEAS3:MAXimum                            #1074                GET 4131F6DC
MEASUrement:MEAS3:MEAN                               #1075                GET 4131F6EC
MEASUrement:MEAS3:MINImum                            #1076                GET 4131F6FC
MEASUrement:MEAS3:SOURCE1                            #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS3:SOURCE2                            #1068  SET 4131F63C  GET 4131F64C  P0_42B1A450
MEASUrement:MEAS3:SOUrce                             #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS3:STATE                              #1069  SET 4131F65C  GET 4131F66C  P1_BoolNrf
MEASUrement:MEAS3:STDdev                             #1077                GET 4131F70C
MEASUrement:MEAS3:TYPe                               #1070  SET 4131F67C  GET 4131F68C  P0_42B1A2B0
MEASUrement:MEAS3:UNIts                              #1071  SET 4131F69C  GET 4131F6AC  P1_String
MEASUrement:MEAS3:VALue                              #1072                GET 4131F6BC
MEASUrement:MEAS4:COUNt                              #1073                GET 4131F6CC
MEASUrement:MEAS4:DATa                               #1062                GET 4131F59C
MEASUrement:MEAS4:DELay                              #1063                GET 4131F5AC
MEASUrement:MEAS4:DELay:DIREction                    #1064  SET 4131F5BC  GET 4131F5CC  P0_42B1A2D0
MEASUrement:MEAS4:DELay:EDGE1                        #1065  SET 4131F5DC  GET 4131F5EC  P0_42B1A2BC
MEASUrement:MEAS4:DELay:EDGE2                        #1066  SET 4131F5FC  GET 4131F60C  P0_42B1A2BC
MEASUrement:MEAS4:MAXimum                            #1074                GET 4131F6DC
MEASUrement:MEAS4:MEAN                               #1075                GET 4131F6EC
MEASUrement:MEAS4:MINImum                            #1076                GET 4131F6FC
MEASUrement:MEAS4:SOURCE1                            #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS4:SOURCE2                            #1068  SET 4131F63C  GET 4131F64C  P0_42B1A450
MEASUrement:MEAS4:SOUrce                             #1067  SET 4131F61C  GET 4131F62C  P0_42B1A450
MEASUrement:MEAS4:STATE                              #1069  SET 4131F65C  GET 4131F66C  P1_BoolNrf
MEASUrement:MEAS4:STDdev                             #1077                GET 4131F70C
MEASUrement:MEAS4:TYPe                               #1070  SET 4131F67C  GET 4131F68C  P0_42B1A2B0
MEASUrement:MEAS4:UNIts                              #1071  SET 4131F69C  GET 4131F6AC  P1_String
MEASUrement:MEAS4:VALue                              #1072                GET 4131F6BC
MEASUrement:REFLevel                                 #1079                GET 4131F734
MEASUrement:REFLevel:ABSolute:HIGH                   #1080  SET 4131F740  GET 4131F754  P0_42B1EC44  <0>
MEASUrement:REFLevel:ABSolute:LOW                    #1080  SET 4131F740  GET 4131F754  P0_42B1EC44  <1>
MEASUrement:REFLevel:ABSolute:MID                    #1080  SET 4131F740  GET 4131F754  P0_42B1EC44  <2>
MEASUrement:REFLevel:ABSolute:MID2                   #1080  SET 4131F740  GET 4131F754  P0_42B1EC44  <2>
MEASUrement:REFLevel:METHod                          #1081  SET 4131F764  GET 4131F770  P0_42B1A1F4
MEASUrement:REFLevel:PERCent:HIGH                    #1082  SET 4131F77C  GET 4131F790  P0_42B1EC44  <0>
MEASUrement:REFLevel:PERCent:LOW                     #1082  SET 4131F77C  GET 4131F790  P0_42B1EC44  <1>
MEASUrement:REFLevel:PERCent:MID                     #1082  SET 4131F77C  GET 4131F790  P0_42B1EC44  <2>
MEASUrement:REFLevel:PERCent:MID2                    #1082  SET 4131F77C  GET 4131F790  P0_42B1EC44  <2>
MEASUrement:SNAPShot                                 #1083  SET 4131F7A0
MEASure:ACRms                                        #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <24>
MEASure:ALL                                          #0389  SET 41315430
MEASure:ANGLe                                        #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <6>
MEASure:APParent                                     #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <4>
MEASure:AREa                                         #0357  SET 41314574  GET 413145C0  P0_42B1DA84
MEASure:BRATe                                        #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <37>
MEASure:BWIDth                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <23>
MEASure:CGRade:EHEight                               #0384  SET 413153B0  GET 413153B4
MEASure:CGRade:EWIDth                                #0385  SET 413153C0  GET 413153C4
MEASure:CLEar                                        #0361  SET 41314994
MEASure:CLOCk                                        #0280  SET 41313178  GET 41313184  P1_BoolNrf
MEASure:CLOCk:METHod                                 #0281  SET 41313190  GET 41313230  P0_42B1DDD0
MEASure:COUNter                                      #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <17>
MEASure:CPLoss                                       #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <9>
MEASure:CRESt                                        #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <27>
MEASure:CTCNwidth                                    #0383  SET 4131534C  GET 41315374  P0_42B1D668  <39>
MEASure:CTCPwidth                                    #0383  SET 4131534C  GET 41315374  P0_42B1D668  <38>
MEASure:DEFine                                       #0360  SET 41314808  GET 41314934  P0_42B1D670
MEASure:DELTatime                                    #0351  SET 41314234  GET 413142A8  P0_42B1D328
MEASure:DELTatime:DEFine                             #0352  SET 41314328  GET 41314374  P0_42B1D3B4
MEASure:DELay                                        #0351  SET 41314234  GET 413142A8  P0_42B1D328
MEASure:DELay:DEFine                                 #0352  SET 41314328  GET 41314374  P0_42B1D3B4
MEASure:DUAL:CHARge                                  #0376  SET 41314CF8  GET 41314D6C  P0_42B1DA84
MEASure:DUAL:VAMPlitude                              #0375  SET 41314C40  GET 41314C94  P0_42B1D668  <12>
MEASure:DUAL:VAVerage                                #0377  SET 41314DEC  GET 41314E60  P0_42B1DA84
MEASure:DUAL:VBASe                                   #0375  SET 41314C40  GET 41314C94  P0_42B1D668  <13>
MEASure:DUAL:VPP                                     #0375  SET 41314C40  GET 41314C94  P0_42B1D668  <11>
MEASure:DUAL:VRMS                                    #0378  SET 41314EE0  GET 41314F74  P0_42B1D8A0
MEASure:DUTYcycle                                    #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <10>
MEASure:EFBits                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <25>
MEASure:EFFiciency                                   #0374  SET 41314C30  GET 41314C34
MEASure:ELOSs                                        #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <32>
MEASure:ENABle                                       #0407  SET 413157C8  GET 413157D8  P1_BoolNrf
MEASure:FACTor                                       #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <3>
MEASure:FALLtime                                     #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <12>
MEASure:FFT:ACPR                                     #0405  SET 41315608  GET 41315670  P1_Float64
MEASure:FFT:CPOWer                                   #0403  SET 41315504  GET 4131552C  P0_42B1D668
MEASure:FFT:OBW                                      #0404  SET 41315568  GET 413155B0  P1_Float64
MEASure:FFT:THD                                      #0406  SET 413156E8  GET 41315750  P0_42B1D334
MEASure:FREQuency                                    #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <6>
MEASure:HIST1:BWIDth                                 #0390                GET 41315434
MEASure:HIST1:HITS                                   #0391                GET 41315444
MEASure:HIST1:M1S                                    #0392                GET 41315454
MEASure:HIST1:M2S                                    #0393                GET 41315464
MEASure:HIST1:M3S                                    #0394                GET 41315474
MEASure:HIST1:MAXimum                                #0395                GET 41315484
MEASure:HIST1:MEAN                                   #0398                GET 413154B4
MEASure:HIST1:MEDian                                 #0397                GET 413154A4
MEASure:HIST1:MINimum                                #0396                GET 41315494
MEASure:HIST1:MODE                                   #0399                GET 413154C4
MEASure:HIST1:PEAK                                   #0400                GET 413154D4
MEASure:HIST1:PP                                     #0401                GET 413154E4
MEASure:HIST1:PPEak                                  #0401                GET 413154E4
MEASure:HIST1:SDEViation                             #0402                GET 413154F4
MEASure:HIST1:STDDev                                 #0402                GET 413154F4
MEASure:HIST2:BWIDth                                 #0390                GET 41315434
MEASure:HIST2:HITS                                   #0391                GET 41315444
MEASure:HIST2:M1S                                    #0392                GET 41315454
MEASure:HIST2:M2S                                    #0393                GET 41315464
MEASure:HIST2:M3S                                    #0394                GET 41315474
MEASure:HIST2:MAXimum                                #0395                GET 41315484
MEASure:HIST2:MEAN                                   #0398                GET 413154B4
MEASure:HIST2:MEDian                                 #0397                GET 413154A4
MEASure:HIST2:MINimum                                #0396                GET 41315494
MEASure:HIST2:MODE                                   #0399                GET 413154C4
MEASure:HIST2:PEAK                                   #0400                GET 413154D4
MEASure:HIST2:PP                                     #0401                GET 413154E4
MEASure:HIST2:PPEak                                  #0401                GET 413154E4
MEASure:HIST2:SDEViation                             #0402                GET 413154F4
MEASure:HIST2:STDDev                                 #0402                GET 413154F4
MEASure:HIST3:BWIDth                                 #0390                GET 41315434
MEASure:HIST3:HITS                                   #0391                GET 41315444
MEASure:HIST3:M1S                                    #0392                GET 41315454
MEASure:HIST3:M2S                                    #0393                GET 41315464
MEASure:HIST3:M3S                                    #0394                GET 41315474
MEASure:HIST3:MAXimum                                #0395                GET 41315484
MEASure:HIST3:MEAN                                   #0398                GET 413154B4
MEASure:HIST3:MEDian                                 #0397                GET 413154A4
MEASure:HIST3:MINimum                                #0396                GET 41315494
MEASure:HIST3:MODE                                   #0399                GET 413154C4
MEASure:HIST3:PEAK                                   #0400                GET 413154D4
MEASure:HIST3:PP                                     #0401                GET 413154E4
MEASure:HIST3:PPEak                                  #0401                GET 413154E4
MEASure:HIST3:SDEViation                             #0402                GET 413154F4
MEASure:HIST3:STDDev                                 #0402                GET 413154F4
MEASure:HIST4:BWIDth                                 #0390                GET 41315434
MEASure:HIST4:HITS                                   #0391                GET 41315444
MEASure:HIST4:M1S                                    #0392                GET 41315454
MEASure:HIST4:M2S                                    #0393                GET 41315464
MEASure:HIST4:M3S                                    #0394                GET 41315474
MEASure:HIST4:MAXimum                                #0395                GET 41315484
MEASure:HIST4:MEAN                                   #0398                GET 413154B4
MEASure:HIST4:MEDian                                 #0397                GET 413154A4
MEASure:HIST4:MINimum                                #0396                GET 41315494
MEASure:HIST4:MODE                                   #0399                GET 413154C4
MEASure:HIST4:PEAK                                   #0400                GET 413154D4
MEASure:HIST4:PP                                     #0401                GET 413154E4
MEASure:HIST4:PPEak                                  #0401                GET 413154E4
MEASure:HIST4:SDEViation                             #0402                GET 413154F4
MEASure:HIST4:STDDev                                 #0402                GET 413154F4
MEASure:HIST:BWIDth                                  #0390                GET 41315434
MEASure:HIST:HITS                                    #0391                GET 41315444
MEASure:HIST:M1S                                     #0392                GET 41315454
MEASure:HIST:M2S                                     #0393                GET 41315464
MEASure:HIST:M3S                                     #0394                GET 41315474
MEASure:HIST:MAXimum                                 #0395                GET 41315484
MEASure:HIST:MEAN                                    #0398                GET 413154B4
MEASure:HIST:MEDian                                  #0397                GET 413154A4
MEASure:HIST:MINimum                                 #0396                GET 41315494
MEASure:HIST:MODE                                    #0399                GET 413154C4
MEASure:HIST:PEAK                                    #0400                GET 413154D4
MEASure:HIST:PP                                      #0401                GET 413154E4
MEASure:HIST:PPEak                                   #0401                GET 413154E4
MEASure:HIST:SDEViation                              #0402                GET 413154F4
MEASure:HIST:STDDev                                  #0402                GET 413154F4
MEASure:HISTOGRAM1:BWIDth                            #0390                GET 41315434
MEASure:HISTOGRAM1:HITS                              #0391                GET 41315444
MEASure:HISTOGRAM1:M1S                               #0392                GET 41315454
MEASure:HISTOGRAM1:M2S                               #0393                GET 41315464
MEASure:HISTOGRAM1:M3S                               #0394                GET 41315474
MEASure:HISTOGRAM1:MAXimum                           #0395                GET 41315484
MEASure:HISTOGRAM1:MEAN                              #0398                GET 413154B4
MEASure:HISTOGRAM1:MEDian                            #0397                GET 413154A4
MEASure:HISTOGRAM1:MINimum                           #0396                GET 41315494
MEASure:HISTOGRAM1:MODE                              #0399                GET 413154C4
MEASure:HISTOGRAM1:PEAK                              #0400                GET 413154D4
MEASure:HISTOGRAM1:PP                                #0401                GET 413154E4
MEASure:HISTOGRAM1:PPEak                             #0401                GET 413154E4
MEASure:HISTOGRAM1:SDEViation                        #0402                GET 413154F4
MEASure:HISTOGRAM1:STDDev                            #0402                GET 413154F4
MEASure:HISTOGRAM2:BWIDth                            #0390                GET 41315434
MEASure:HISTOGRAM2:HITS                              #0391                GET 41315444
MEASure:HISTOGRAM2:M1S                               #0392                GET 41315454
MEASure:HISTOGRAM2:M2S                               #0393                GET 41315464
MEASure:HISTOGRAM2:M3S                               #0394                GET 41315474
MEASure:HISTOGRAM2:MAXimum                           #0395                GET 41315484
MEASure:HISTOGRAM2:MEAN                              #0398                GET 413154B4
MEASure:HISTOGRAM2:MEDian                            #0397                GET 413154A4
MEASure:HISTOGRAM2:MINimum                           #0396                GET 41315494
MEASure:HISTOGRAM2:MODE                              #0399                GET 413154C4
MEASure:HISTOGRAM2:PEAK                              #0400                GET 413154D4
MEASure:HISTOGRAM2:PP                                #0401                GET 413154E4
MEASure:HISTOGRAM2:PPEak                             #0401                GET 413154E4
MEASure:HISTOGRAM2:SDEViation                        #0402                GET 413154F4
MEASure:HISTOGRAM2:STDDev                            #0402                GET 413154F4
MEASure:HISTOGRAM3:BWIDth                            #0390                GET 41315434
MEASure:HISTOGRAM3:HITS                              #0391                GET 41315444
MEASure:HISTOGRAM3:M1S                               #0392                GET 41315454
MEASure:HISTOGRAM3:M2S                               #0393                GET 41315464
MEASure:HISTOGRAM3:M3S                               #0394                GET 41315474
MEASure:HISTOGRAM3:MAXimum                           #0395                GET 41315484
MEASure:HISTOGRAM3:MEAN                              #0398                GET 413154B4
MEASure:HISTOGRAM3:MEDian                            #0397                GET 413154A4
MEASure:HISTOGRAM3:MINimum                           #0396                GET 41315494
MEASure:HISTOGRAM3:MODE                              #0399                GET 413154C4
MEASure:HISTOGRAM3:PEAK                              #0400                GET 413154D4
MEASure:HISTOGRAM3:PP                                #0401                GET 413154E4
MEASure:HISTOGRAM3:PPEak                             #0401                GET 413154E4
MEASure:HISTOGRAM3:SDEViation                        #0402                GET 413154F4
MEASure:HISTOGRAM3:STDDev                            #0402                GET 413154F4
MEASure:HISTOGRAM4:BWIDth                            #0390                GET 41315434
MEASure:HISTOGRAM4:HITS                              #0391                GET 41315444
MEASure:HISTOGRAM4:M1S                               #0392                GET 41315454
MEASure:HISTOGRAM4:M2S                               #0393                GET 41315464
MEASure:HISTOGRAM4:M3S                               #0394                GET 41315474
MEASure:HISTOGRAM4:MAXimum                           #0395                GET 41315484
MEASure:HISTOGRAM4:MEAN                              #0398                GET 413154B4
MEASure:HISTOGRAM4:MEDian                            #0397                GET 413154A4
MEASure:HISTOGRAM4:MINimum                           #0396                GET 41315494
MEASure:HISTOGRAM4:MODE                              #0399                GET 413154C4
MEASure:HISTOGRAM4:PEAK                              #0400                GET 413154D4
MEASure:HISTOGRAM4:PP                                #0401                GET 413154E4
MEASure:HISTOGRAM4:PPEak                             #0401                GET 413154E4
MEASure:HISTOGRAM4:SDEViation                        #0402                GET 413154F4
MEASure:HISTOGRAM4:STDDev                            #0402                GET 413154F4
MEASure:HISTOGRAM:BWIDth                             #0390                GET 41315434
MEASure:HISTOGRAM:HITS                               #0391                GET 41315444
MEASure:HISTOGRAM:M1S                                #0392                GET 41315454
MEASure:HISTOGRAM:M2S                                #0393                GET 41315464
MEASure:HISTOGRAM:M3S                                #0394                GET 41315474
MEASure:HISTOGRAM:MAXimum                            #0395                GET 41315484
MEASure:HISTOGRAM:MEAN                               #0398                GET 413154B4
MEASure:HISTOGRAM:MEDian                             #0397                GET 413154A4
MEASure:HISTOGRAM:MINimum                            #0396                GET 41315494
MEASure:HISTOGRAM:MODE                               #0399                GET 413154C4
MEASure:HISTOGRAM:PEAK                               #0400                GET 413154D4
MEASure:HISTOGRAM:PP                                 #0401                GET 413154E4
MEASure:HISTOGRAM:PPEak                              #0401                GET 413154E4
MEASure:HISTOGRAM:SDEViation                         #0402                GET 413154F4
MEASure:HISTOGRAM:STDDev                             #0402                GET 413154F4
MEASure:IPOWer                                       #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <33>
MEASure:JITTer:HISTogram                             #0264  SET 41312CC4  GET 41312CD0  P1_BoolNrf
MEASure:JITTer:HISTogram:APPLy                       #0263  SET 41312CBC
MEASure:JITTer:MEASurement                           #0262  SET 41312C40  GET 41312C80  P0_42B1DE54
MEASure:JITTer:SPECtrum                              #0273  SET 41312ED0  GET 41312EDC  P1_BoolNrf
MEASure:JITTer:SPECtrum:APPLy                        #0272  SET 41312EC8
MEASure:JITTer:SPECtrum:HORizontal:POSition          #0278  SET 413130B0  GET 413130F0  P1_Float64
MEASure:JITTer:SPECtrum:HORizontal:RANGe             #0279  SET 4131312C  GET 4131316C  P1_Float64
MEASure:JITTer:SPECtrum:VERTical:OFFSet              #0276  SET 41313010  GET 41313050  P1_Float64
MEASure:JITTer:SPECtrum:VERTical:RANGe               #0277  SET 4131305C  GET 4131306C  P0_42B1EC44
MEASure:JITTer:SPECtrum:VERTical:TYPE                #0275  SET 41312F94  GET 41312FD4  P0_42B1E4E4
MEASure:JITTer:SPECtrum:WINDow                       #0274  SET 41312F18  GET 41312F58  P0_42B1E538
MEASure:JITTer:STATe                                 #0261  SET 41312BC4  GET 41312C04  P1_BoolNrf
MEASure:JITTer:TRENd                                 #0266  SET 41312D14  GET 41312D20  P1_BoolNrf
MEASure:JITTer:TRENd:APPLy                           #0265  SET 41312D0C
MEASure:JITTer:TRENd:SMOoth                          #0270  SET 41312E04  GET 41312E10  P1_BoolNrf
MEASure:JITTer:TRENd:SMOoth:APPLy                    #0269  SET 41312DFC
MEASure:JITTer:TRENd:SMOoth:POINts                   #0271  SET 41312E4C  GET 41312E8C  P0_42B1EC44
MEASure:JITTer:TRENd:VERTical:OFFSet                 #0267  SET 41312D5C  GET 41312D9C  P1_Float64
MEASure:JITTer:TRENd:VERTical:RANGe                  #0268  SET 41312DA8  GET 41312DB8  P0_42B1EC44
MEASure:LOWer                                        #0387  SET 413153E8  GET 413153FC  P1_Float64   <1>
MEASure:NCJitter                                     #0382  SET 41315280  GET 413152E0  P0_42B1A8F4
MEASure:NDUTy                                        #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <36>
MEASure:NEDGes                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <19>
MEASure:NPERiod                                      #0381  SET 413151B4  GET 41315214  P0_42B1A8F4
MEASure:NPULses                                      #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <21>
MEASure:NWIDth                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <9>
MEASure:OFFTime                                      #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <8>
MEASure:ONTime                                       #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <7>
MEASure:OPOWer                                       #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <34>
MEASure:OVERshoot                                    #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <13>
MEASure:PCURrent                                     #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <29>
MEASure:PEDGes                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <20>
MEASure:PERiod                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <7>
MEASure:PHASe                                        #0353  SET 41314380  GET 413143CC  P0_42B1D668
MEASure:PLOSs                                        #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <31>
MEASure:PPULses                                      #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <22>
MEASure:PREShoot                                     #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <14>
MEASure:PWIDth                                       #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <8>
MEASure:RDSon                                        #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <10>
MEASure:REACtive                                     #0373  SET 41314B78  GET 41314BCC  P0_42B1A8F4  <5>
MEASure:REAL                                         #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <26>
MEASure:RESults                                      #0365                GET 41314A4C
MEASure:RIPPle                                       #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <28>
MEASure:RISetime                                     #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <11>
MEASure:RTEYe:EHEight                                #0384  SET 413153B0  GET 413153B4
MEASure:RTEYe:EWIDth                                 #0385  SET 413153C0  GET 413153C4
MEASure:SCRatch                                      #0361  SET 41314994
MEASure:SDEViation                                   #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <18>
MEASure:SETup                                        #0349                GET 413141B8
MEASure:SHOW                                         #0362  SET 413149A4  GET 413149B0  P1_BoolNrf
MEASure:SOURce                                       #0354  SET 4131442C  GET 41314458  P0_42B1D668
MEASure:STATistics                                   #0366  SET 41314A58  GET 41314A80  P0_42B1D440
MEASure:STATistics:DISPlay                           #0367  SET 41314A8C  GET 41314A9C  P1_BoolNrf
MEASure:STATistics:INCRement                         #0369  SET 41314AC0
MEASure:STATistics:MCOunt                            #0371  SET 41314AE8  GET 41314B08  P0_42B1D3DC
MEASure:STATistics:RESet                             #0368  SET 41314AB0
MEASure:STATistics:RSDeviation                       #0370  SET 41314AC4  GET 41314AD4  P1_BoolNrf
MEASure:TDELta                                       #0296  SET 413134AC  GET 413134C0               <4>
MEASure:TEDGe                                        #0363                GET 413149BC
MEASure:THResholds                                   #0386  SET 413153D0  GET 413153DC  P0_42B1D484
MEASure:TIEClock                                     #0379  SET 41315014  GET 41315088  P0_42B1A8F4
MEASure:TIEData                                      #0380  SET 41315108  GET 41315154  P0_42B1A8F4
MEASure:TMAX                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <15>
MEASure:TMIN                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <16>
MEASure:TRESponse                                    #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <30>
MEASure:TSTArt                                       #0296  SET 413134AC  GET 413134C0  P1_Float64   <0>
MEASure:TSTOp                                        #0296  SET 413134AC  GET 413134C0  P1_Float64   <1>
MEASure:TVALue                                       #0355                GET 4131446C
MEASure:TVOLt                                        #0355                GET 4131446C
MEASure:UPPer                                        #0387  SET 413153E8  GET 413153FC  P1_Float64   <0>
MEASure:VAMPlitude                                   #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <3>
MEASure:VAVerage                                     #0356  SET 413144C8  GET 41314514  P0_42B1DA84
MEASure:VBASe                                        #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <5>
MEASure:VCESat                                       #0372  SET 41314B14  GET 41314B3C  P0_42B1D668  <35>
MEASure:VDELta                                       #0296  SET 413134AC  GET 413134C0               <5>
MEASure:VMAX                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <1>
MEASure:VMIN                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <2>
MEASure:VPP                                          #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <0>
MEASure:VRATio                                       #0358  SET 41314620  GET 41314694  P0_42B1DA84
MEASure:VRMS                                         #0359  SET 41314714  GET 41314788  P0_42B1D8A0
MEASure:VSTArt                                       #0296  SET 413134AC  GET 413134C0  P1_Float64   <2>
MEASure:VSTOp                                        #0296  SET 413134AC  GET 413134C0  P1_Float64   <3>
MEASure:VTIMe                                        #0364                GET 413149FC
MEASure:VTOP                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <4>
MEASure:WINDow                                       #0388  SET 4131540C  GET 4131541C  P0_42B1D408
MEASure:XMAX                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <15>
MEASure:XMIN                                         #0350  SET 413141D0  GET 413141F8  P0_42B1D668  <16>
MESSage:CLEAR                                        #1197  SET 4132013C
MESSage:SHOW                                         #1196  SET 41320124  GET 41320130  P1_String
MTE                                                  #0423  SET 41315AD0  GET 41315AE4  P1_Int16
MTEE                                                 #0423  SET 41315AD0  GET 41315AE4  P1_Int16
MTEENABLE                                            #0423  SET 41315AD0  GET 41315AE4  P1_Int16
MTERegister:CONDition                                #0425                GET 41315B0C
MTERegister:EVENt                                    #0424                GET 41315AF8
MTESt:AFIT                                           #0342  SET 412119B0                P0_42B1DA94
MTESt:ALIGNFIT                                       #0342  SET 412119B0                P0_42B1DA94
MTESt:ALL                                            #0310  SET 413137A0  GET 413137E0  P1_BoolNrf
MTESt:AMASk:CREate                                   #0311  SET 4131381C
MTESt:AMASk:SAVE                                     #0461  SET 41316294                P1_Int32
MTESt:AMASk:SOURce                                   #0308  SET 41313718  GET 41313758  P0_42B1A6C8
MTESt:AMASk:STORe                                    #0461  SET 41316294                P1_Int32
MTESt:AMASk:UNITs                                    #0312  SET 41313854  GET 41313894  P0_42B1DAAC
MTESt:AMASk:XDELta                                   #0313  SET 413138A0  GET 413138B0  P1_Float64
MTESt:AMASk:YDELta                                   #0314  SET 413138BC  GET 413138CC  P1_Float64
MTESt:AVERage                                        #0334  SET 41314070  GET 4131407C  P1_BoolNrf
MTESt:AVERage:COUNt                                  #0018  SET 4130FF20  GET 4130FF30  P0_42B1EC44
MTESt:CHANnel                                        #0336                GET 413140C4
MTESt:COUNt:FWAVeforms                               #0315                GET 413138D8
MTESt:COUNt:RENable                                  #0318  SET 41313950  GET 41313990  P1_BoolNrf
MTESt:COUNt:RESet                                    #0317  SET 41313910
MTESt:COUNt:TIME                                     #0319                GET 4131399C
MTESt:COUNt:WAVeforms                                #0316                GET 41313904
MTESt:DATA                                           #0303  SET 41313560  GET 41313564  P1_FileDef
MTESt:DELete                                         #0304  SET 41313598  GET 413135D8
MTESt:ENABle                                         #0305  SET 41313614  GET 41313654  P1_BoolNrf
MTESt:ISENabled                                      #0337                GET 413140D8
MTESt:LOCK                                           #0306  SET 41313690  GET 413136D0  P1_BoolNrf
MTESt:NREGions                                       #0307                GET 413136DC
MTESt:RMODe                                          #0320  SET 413139D8  GET 41313A18  P0_42B1DAA4
MTESt:RMODe:FACTion:ENABle                           #0324  SET 41313BC8  GET 41313C08  P1_BoolNrf
MTESt:RMODe:FACTion:MEASure                          #0328  SET 41313DB8  GET 41313DF8  P1_BoolNrf
MTESt:RMODe:FACTion:PRINt                            #0325  SET 41313C44  GET 41313C84  P1_BoolNrf
MTESt:RMODe:FACTion:SAVE                             #0326  SET 41313CC0  GET 41313D00  P1_BoolNrf
MTESt:RMODe:FACTion:STOP                             #0327  SET 41313D3C  GET 41313D7C  P1_BoolNrf
MTESt:RMODe:SIGMa                                    #0322  SET 41313AD0  GET 41313B10  P1_Float64
MTESt:RMODe:TIME                                     #0321  SET 41313A54  GET 41313A94  P1_Float64
MTESt:RMODe:WAVeforms                                #0323  SET 41313B4C  GET 41313B8C  P1_Float64
MTESt:RUMode                                         #0335  SET 41314088  GET 413140B8  P0_42B1DAA4
MTESt:RUMode:SOFailure                               #0327  SET 41313D3C  GET 41313D7C  P1_BoolNrf
MTESt:SCALe:BIND                                     #0329  SET 41313E34  GET 41313E74  P1_BoolNrf
MTESt:SCALe:X1                                       #0330  SET 41313EB0  GET 41313EF0  P1_Float64
MTESt:SCALe:XDELta                                   #0331  SET 41313F2C  GET 41313F6C  P1_Float64
MTESt:SCALe:Y1                                       #0332  SET 41313FA8  GET 41313FE8  P1_Float64
MTESt:SCALe:Y2                                       #0333  SET 41314024  GET 41314064  P1_Float64
MTESt:SETup                                          #0302                GET 4131354C
MTESt:SOURce                                         #0308  SET 41313718  GET 41313758  P0_42B1A6C8
MTESt:STARt                                          #0429  SET 41315D34                             <0>
MTESt:STOP                                           #0429  SET 41315D34                             <1>
MTESt:TITLe                                          #0309                GET 41313764
MTESt:TRIGger:SOURce                                 #1011  SET 4131EF14  GET 4131EF24  P0_42B1B288
MTESt:TSEQuence                                      #0338                GET 413140F0
MTESt:TSEQuence:CAN:FD                               #0346  SET 413141A4                P1_Int32
MTESt:TSEQuence:CAN:HIGH                             #0344  SET 4131418C                P1_Int32
MTESt:TSEQuence:CAN:LOW                              #0345  SET 41314198                P1_Int32
MTESt:TSEQuence:CODelay                              #0339  SET 413140FC  GET 41314108  P1_BoolNrf
MTESt:TSEQuence:DLOGger                              #0347  SET 413141B0
MTESt:TSEQuence:FLEXray:TP1                          #0341  SET 41314160                P1_Int32
MTESt:TSEQuence:FLEXray:TP4                          #0340  SET 41314114                P1_Int32
MTESt:TSEQuence:FSWeep                               #0348  SET 413141B4
MTESt:TSEQuence:M1553                                #0343  SET 41314174                P1_Float64
OPC                                                  #0005  SET 4130FE58  GET 4130FE60
OPEE                                                 #0414  SET 413159E0  GET 413159F4  P1_Int16
OPERegister:CONDition                                #0416                GET 41315A1C
OPERegister:EVENt                                    #0415                GET 41315A08
OPT                                                  #0006                GET 4130FE6C
OVLRegister:EVENt                                    #0427                GET 41315B48
OVLenable                                            #0426  SET 41315B20  GET 41315B34  P1_Int16
PEek                                                 #0438                GET 41315E30
PO                                                   #0439  SET 41315E94                P1_UInt32
POD1:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
POD1:SETup                                           #0115                GET 41310E44
POD1:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
POD1:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
POD2:DISPlay                                         #0116  SET 41310E58  GET 41310E68  P1_BoolNrf
POD2:SETup                                           #0115                GET 41310E44
POD2:SIZE                                            #0119  SET 41310EB8  GET 41310EC8  P0_42B1E87C
POD2:THReshold                                       #0120  SET 41310EDC  GET 41310F1C  P0_42B1E89C
POKE                                                 #0439  SET 41315E94                P1_UInt32
POWer:AC:PRESENt                                     #1044                GET 4131FE90
POWer:ANALysis                                       #1265  SET 41321390  GET 413213D0  P0_42B1A654
POWer:BACKLight                                      #1043  SET 4131F3E0  GET 4131F408  P0_42B1A390
POWer:CLResponse                                     #0034                GET 4131014C               <1>
POWer:CLResponse:APPLy                               #0035  SET 41310160
POWer:CLResponse:DATA                                #0036                GET 41310168
POWer:CLResponse:DATA:GMARgin                        #0037                GET 41310190
POWer:CLResponse:DATA:GMARgin:FREQuency              #0038                GET 413101A0
POWer:CLResponse:DATA:PMARgin                        #0039                GET 413101B0
POWer:CLResponse:DATA:PMARgin:FREQuency              #0040                GET 413101C0
POWer:CLResponse:ENABle                              #0041  SET 413101D0  GET 413101E0  P1_BoolNrf
POWer:CLResponse:FREQuency:MAXimum                   #0043  SET 41310218  GET 41310228  P1_Float64
POWer:CLResponse:FREQuency:MINimum                   #0042  SET 413101F4  GET 41310204  P1_Float64
POWer:CLResponse:FREQuency:MODE                      #0045  SET 41310260  GET 41310270  P0_42B1EB60
POWer:CLResponse:FREQuency:SINGle                    #0044  SET 4131023C  GET 4131024C  P1_Float64
POWer:CLResponse:FREQuency:STARt                     #0042  SET 413101F4  GET 41310204  P1_Float64
POWer:CLResponse:FREQuency:STOP                      #0043  SET 41310218  GET 41310228  P1_Float64
POWer:CLResponse:PPDecade                            #0049  SET 41310330  GET 41310340  P0_42B1EC44
POWer:CLResponse:RUN                                 #0035  SET 41310160
POWer:CLResponse:SOURce:INPut                        #0046  SET 41310284  GET 41310294  P0_42B1A6C8
POWer:CLResponse:SOURce:OUTPut                       #0047  SET 413102A8  GET 413102B8  P0_42B1A6C8
POWer:CLResponse:TRACe                               #0048  SET 413102CC  GET 41310320  P0_42B1EB04
POWer:CLResponse:WGEN:LOAD                           #0052  SET 413103FC  GET 4131040C  P0_42B1A958
POWer:CLResponse:WGEN:VOLTage                        #0050  SET 41310354  GET 4131039C  P1_Float64
POWer:CLResponse:WGEN:VOLTage:PROFile                #0051  SET 413103D8  GET 413103E8  P1_BoolNrf
POWer:DESKew                                         #1301  SET 41322140
POWer:EFFiciency:APPLy                               #1303  SET 413221C0
POWer:EFFiciency:TYPE                                #1302  SET 41322174  GET 413221B4  P0_42B1A4A4
POWer:ENABle                                         #1264  SET 41321314  GET 41321354  P1_BoolNrf
POWer:HARMonics:APPLy                                #1289  SET 41321E90
POWer:HARMonics:DATA                                 #1298                GET 41322044
POWer:HARMonics:DISPlay                              #1292  SET 41321FBC  GET 41321FFC  P0_42B1A594
POWer:HARMonics:FAILcount                            #1296                GET 4132202C
POWer:HARMonics:LINe                                 #1290  SET 41321EC4  GET 41321F04  P0_42B1A5F4
POWer:HARMonics:POWerfactor                          #1294                GET 41322014
POWer:HARMonics:RPOWer                               #1299  SET 41322078  GET 413220B8  P0_42B1A5AC
POWer:HARMonics:RPOWer:USER                          #1300  SET 413220F4  GET 41322134  P1_Float64
POWer:HARMonics:RUNCount                             #1297                GET 41322038
POWer:HARMonics:STANdard                             #1291  SET 41321F40  GET 41321F80  P0_42B1A5D0
POWer:HARMonics:STATus                               #1293                GET 41322008
POWer:HARMonics:THD                                  #1295                GET 41322020
POWer:INRush:APPLy                                   #1318  SET 4132256C
POWer:INRush:EXIT                                    #1320  SET 41322574
POWer:INRush:NEXT                                    #1319  SET 41322570
POWer:ITYPe                                          #1266  SET 4132140C  GET 4132144C  P0_42B1A480
POWer:MODulation:APPLy                               #1305  SET 413221C8
POWer:MODulation:SOURce                              #1306  SET 413221FC  GET 4132223C  P0_42B1A554
POWer:MODulation:TYPE                                #1307  SET 41322248  GET 41322254  P0_42B1A53C
POWer:ONOFf:APPLy                                    #1327  SET 413226F8
POWer:ONOFf:EXIT                                     #1330  SET 4132277C
POWer:ONOFf:NEXT                                     #1329  SET 41322778
POWer:ONOFf:TEST                                     #1328  SET 4132272C  GET 4132276C  P1_BoolNrf
POWer:ONOFf:THResholds                               #1331  SET 41322780  GET 413227B8  P0_42B1A468
POWer:PSRR                                           #0034                GET 4131014C               <0>
POWer:PSRR:APPLy                                     #0035  SET 41310160
POWer:PSRR:DATA                                      #0036                GET 41310168
POWer:PSRR:ENABle                                    #0041  SET 413101D0  GET 413101E0  P1_BoolNrf
POWer:PSRR:FREQuency:MAXimum                         #0043  SET 41310218  GET 41310228  P1_Float64
POWer:PSRR:FREQuency:MINimum                         #0042  SET 413101F4  GET 41310204  P1_Float64
POWer:PSRR:FREQuency:MODE                            #0045  SET 41310260  GET 41310270  P0_42B1EB60
POWer:PSRR:FREQuency:SINGle                          #0044  SET 4131023C  GET 4131024C  P1_Float64
POWer:PSRR:FREQuency:STARt                           #0042  SET 413101F4  GET 41310204  P1_Float64
POWer:PSRR:FREQuency:STOP                            #0043  SET 41310218  GET 41310228  P1_Float64
POWer:PSRR:PPDecade                                  #0049  SET 41310330  GET 41310340  P0_42B1EC44
POWer:PSRR:RUN                                       #0035  SET 41310160
POWer:PSRR:SOURce:INPut                              #0046  SET 41310284  GET 41310294  P0_42B1A6C8
POWer:PSRR:SOURce:OUTPut                             #0047  SET 413102A8  GET 413102B8  P0_42B1A6C8
POWer:PSRR:TRACe                                     #0048  SET 413102CC  GET 41310320  P0_42B1EB04
POWer:PSRR:WGEN:LOAD                                 #0052  SET 413103FC  GET 4131040C  P0_42B1A958
POWer:PSRR:WGEN:VOLTage                              #0050  SET 41310354  GET 4131039C  P1_Float64
POWer:PSRR:WGEN:VOLTage:PROFile                      #0051  SET 413103D8  GET 413103E8  P1_BoolNrf
POWer:QUALity:APPLy                                  #1308  SET 41322260
POWer:QUALity:TYPE                                   #1309  SET 41322294  GET 413222D4  P0_42B1A4F4
POWer:RIPPle:APPLy                                   #1304  SET 413221C4
POWer:SIGNals:AUTosetup                              #1267  SET 41321458                P0_42B1A654
POWer:SIGNals:CYCLes:EFFiciency                      #1272  SET 41321684  GET 413216C4  P1_Int32
POWer:SIGNals:CYCLes:HARMonics                       #1271  SET 41321608  GET 41321648  P1_Int32
POWer:SIGNals:CYCLes:QUALity                         #1270  SET 4132158C  GET 413215CC  P1_Int32
POWer:SIGNals:DURation:EFFiciency                    #1276  SET 41321874  GET 413218B4  P1_Float64
POWer:SIGNals:DURation:MODulation                    #1274  SET 4132177C  GET 413217BC  P1_Float64
POWer:SIGNals:DURation:ONOFf:OFF                     #1278  SET 4132196C  GET 413219AC  P1_Float64
POWer:SIGNals:DURation:ONOFf:ON                      #1277  SET 413218F0  GET 41321930  P1_Float64
POWer:SIGNals:DURation:RIPPle                        #1275  SET 413217F8  GET 41321838  P1_Float64
POWer:SIGNals:DURation:TRANsient                     #1273  SET 41321700  GET 41321740  P1_Float64
POWer:SIGNals:IEXPected                              #1268  SET 41321494  GET 413214D4  P1_Float64
POWer:SIGNals:OVERshoot                              #1269  SET 41321510  GET 41321550  P1_Int32
POWer:SIGNals:SOURce:CURR1                           #1287  SET 41321DC8  GET 41321E08  P0_42B1A6C8
POWer:SIGNals:SOURce:CURR2                           #1288  SET 41321E44  GET 41321E84  P0_42B1A6C8
POWer:SIGNals:SOURce:CURRENT1                        #1287  SET 41321DC8  GET 41321E08  P0_42B1A6C8
POWer:SIGNals:SOURce:CURRENT2                        #1288  SET 41321E44  GET 41321E84  P0_42B1A6C8
POWer:SIGNals:SOURce:VOLT1                           #1285  SET 41321CD0  GET 41321D10  P0_42B1A6C8
POWer:SIGNals:SOURce:VOLT2                           #1286  SET 41321D4C  GET 41321D8C  P0_42B1A6C8
POWer:SIGNals:SOURce:VOLTAGE1                        #1285  SET 41321CD0  GET 41321D10  P0_42B1A6C8
POWer:SIGNals:SOURce:VOLTAGE2                        #1286  SET 41321D4C  GET 41321D8C  P0_42B1A6C8
POWer:SIGNals:VMAXimum:INRush                        #1279  SET 413219E8  GET 41321A28  P1_Float64
POWer:SIGNals:VMAXimum:ONOFf:OFF                     #1281  SET 41321AE0  GET 41321B20  P1_Float64
POWer:SIGNals:VMAXimum:ONOFf:ON                      #1280  SET 41321A64  GET 41321AA4  P1_Float64
POWer:SIGNals:VSTeady:ONOFf:OFF                      #1284  SET 41321C54  GET 41321C94  P1_Float64
POWer:SIGNals:VSTeady:ONOFf:ON                       #1283  SET 41321BD8  GET 41321C18  P1_Float64
POWer:SIGNals:VSTeady:TRANsient                      #1282  SET 41321B5C  GET 41321B9C  P1_Float64
POWer:SLEW:APPLy                                     #1310  SET 413222E0
POWer:SLEW:SOURce                                    #1311  SET 413222E4  GET 413222F0  P0_42B1A554
POWer:SWITch:APPLy                                   #1312  SET 413222FC
POWer:SWITch:CONDuction                              #1315  SET 41322428  GET 41322468  P0_42B1A4C4
POWer:SWITch:IREFerence                              #1314  SET 413223AC  GET 413223EC  P1_Int32
POWer:SWITch:RDS                                     #1316  SET 413224A4  GET 413224E4  P1_Float64
POWer:SWITch:VCE                                     #1317  SET 41322520  GET 41322560  P1_Float64
POWer:SWITch:VREFerence                              #1313  SET 41322330  GET 41322370  P1_Int32
POWer:TRANsient:APPLy                                #1321  SET 41322578
POWer:TRANsient:EXIT                                 #1323  SET 41322580
POWer:TRANsient:IINitial                             #1324  SET 413225B4  GET 413225F4  P1_Float64
POWer:TRANsient:INEW                                 #1325  SET 41322630  GET 41322670  P1_Float64
POWer:TRANsient:NEXT                                 #1322  SET 4132257C
POWer:TRANsient:PROMpt                               #1326  SET 413226AC  GET 413226EC  P1_BoolNrf
PRINt                                                #0428  SET 41315B5C  GET 41315C48  P0_42B1D138
PWRRegister:CONDition                                #0422                GET 41315ABC
PWRRegister:EVENt                                    #0421                GET 41315AA8
PWRenable                                            #0420  SET 41315A80  GET 41315A94  P1_Int16
RCL                                                  #0007  SET 4130FE78                P1_Int32
REBoot                                               #0440  SET 4131D494
REC:ARBitrary:STARt                                  #0446  SET 41316040                P1_Int32
REC:DBC:STARt                                        #0447  SET 413160B4                P1_String
REC:FILename                                         #0450  SET 41316124  GET 41316130  P1_String
REC:LDF:STARt                                        #0448  SET 413160E0                P1_String
REC:MASK:ENABle                                      #0443  SET 41315F80  GET 41315FC0  P1_BoolNrf
REC:MASK:STARt                                       #0442  SET 41315F28                P1_Int32
REC:PWD                                              #0451  SET 4131613C  GET 41316148  P1_String
REC:SETup                                            #0441                GET 41315F10
REC:SETup:STARt                                      #0444  SET 41315FCC                P1_Int32
REC:WMEM1:STARt                                      #0445  SET 41315FF4                P1_Int32
REC:WMEM2:STARt                                      #0445  SET 41315FF4                P1_Int32
REC:WMEM3:STARt                                      #0445  SET 41315FF4                P1_Int32
REC:WMEM4:STARt                                      #0445  SET 41315FF4                P1_Int32
REC:WMEMORY1:STARt                                   #0445  SET 41315FF4                P1_Int32
REC:WMEMORY2:STARt                                   #0445  SET 41315FF4                P1_Int32
REC:WMEMORY3:STARt                                   #0445  SET 41315FF4                P1_Int32
REC:WMEMORY4:STARt                                   #0445  SET 41315FF4                P1_Int32
RECA:ARBitrary:STARt                                 #0446  SET 41316040                P1_Int32
RECA:DBC:STARt                                       #0447  SET 413160B4                P1_String
RECA:FILename                                        #0450  SET 41316124  GET 41316130  P1_String
RECA:LDF:STARt                                       #0448  SET 413160E0                P1_String
RECA:MASK:ENABle                                     #0443  SET 41315F80  GET 41315FC0  P1_BoolNrf
RECA:MASK:STARt                                      #0442  SET 41315F28                P1_Int32
RECA:PWD                                             #0451  SET 4131613C  GET 41316148  P1_String
RECA:SETup                                           #0441                GET 41315F10
RECA:SETup:STARt                                     #0444  SET 41315FCC                P1_Int32
RECA:WMEM1:STARt                                     #0445  SET 41315FF4                P1_Int32
RECA:WMEM2:STARt                                     #0445  SET 41315FF4                P1_Int32
RECA:WMEM3:STARt                                     #0445  SET 41315FF4                P1_Int32
RECA:WMEM4:STARt                                     #0445  SET 41315FF4                P1_Int32
RECA:WMEMORY1:STARt                                  #0445  SET 41315FF4                P1_Int32
RECA:WMEMORY2:STARt                                  #0445  SET 41315FF4                P1_Int32
RECA:WMEMORY3:STARt                                  #0445  SET 41315FF4                P1_Int32
RECA:WMEMORY4:STARt                                  #0445  SET 41315FF4                P1_Int32
RECALL:ARBitrary:STARt                               #0446  SET 41316040                P1_Int32
RECALL:DBC:STARt                                     #0447  SET 413160B4                P1_String
RECALL:FILename                                      #0450  SET 41316124  GET 41316130  P1_String
RECALL:LDF:STARt                                     #0448  SET 413160E0                P1_String
RECALL:MASK:ENABle                                   #0443  SET 41315F80  GET 41315FC0  P1_BoolNrf
RECALL:MASK:STARt                                    #0442  SET 41315F28                P1_Int32
RECALL:PWD                                           #0451  SET 4131613C  GET 41316148  P1_String
RECALL:SETup                                         #0441                GET 41315F10
RECALL:SETup:STARt                                   #0444  SET 41315FCC                P1_Int32
RECALL:WMEM1:STARt                                   #0445  SET 41315FF4                P1_Int32
RECALL:WMEM2:STARt                                   #0445  SET 41315FF4                P1_Int32
RECALL:WMEM3:STARt                                   #0445  SET 41315FF4                P1_Int32
RECALL:WMEM4:STARt                                   #0445  SET 41315FF4                P1_Int32
RECALL:WMEMORY1:STARt                                #0445  SET 41315FF4                P1_Int32
RECALL:WMEMORY2:STARt                                #0445  SET 41315FF4                P1_Int32
RECALL:WMEMORY3:STARt                                #0445  SET 41315FF4                P1_Int32
RECALL:WMEMORY4:STARt                                #0445  SET 41315FF4                P1_Int32
RST                                                  #0009  SET 4130FE90
RTEYe:ACQuire                                        #0286  SET 413133BC
RTEYe:SOURce                                         #0285  SET 41313370  GET 413133B0  P0_42B1A6C8
RTEYe:STATe                                          #0284  SET 413132F4  GET 41313334  P1_BoolNrf
RTEYe:TUINtervals                                    #0287                GET 413133C0
RUN                                                  #0429  SET 41315D34                             <0>
SAV                                                  #0008  SET 4130FE84                P1_Int32
SAV:ARBitrary:STARt                                  #0471  SET 413163F4                P1_Int32
SAV:COMPliance:USB:STARt                             #0459  SET 41316244                P1_Int32
SAV:FILename                                         #0450  SET 41316124  GET 41316130  P1_String
SAV:IMAGe:AREA                                       #0453  SET 41316174  GET 41316184  P0_42B1CB20
SAV:IMAGe:FACTors                                    #0454  SET 41316198  GET 413161A8  P1_BoolNrf
SAV:IMAGe:FILEFormat                                 #0455  SET 413161BC  GET 413161C8  P0_42B1CB08
SAV:IMAGe:FORMat                                     #0455  SET 413161BC  GET 413161C8  P0_42B1CB08
SAV:IMAGe:IGColors                                   #0456  SET 413161D4  GET 413161E4  P1_BoolNrf
SAV:IMAGe:INKSaver                                   #0456  SET 413161D4  GET 413161E4  P1_BoolNrf
SAV:IMAGe:PALette                                    #0457  SET 413161F8  GET 41316208  P0_42B1CA94
SAV:IMAGe:STARt                                      #0452  SET 41316154                P1_String
SAV:LISTer:STARt                                     #0458  SET 4131621C                P1_Int32
SAV:MASK:STARt                                       #0461  SET 41316294                P1_Int32
SAV:MULTi:STARt                                      #0465  SET 41316330                P1_Int32
SAV:POWer:STARt                                      #0460  SET 4131626C                P1_Int32
SAV:PWD                                              #0451  SET 4131613C  GET 41316148  P1_String
SAV:RESults:FORMat:CGRade                            #0477  SET 413164C8  GET 413164D4  P1_BoolNrf
SAV:RESults:FORMat:CURSor                            #0473  SET 41316468  GET 41316474  P1_BoolNrf
SAV:RESults:FORMat:HISTogram                         #0475  SET 41316498  GET 413164A4  P1_BoolNrf
SAV:RESults:FORMat:MASK                              #0476  SET 413164B0  GET 413164BC  P1_BoolNrf
SAV:RESults:FORMat:MEASurement                       #0474  SET 41316480  GET 4131648C  P1_BoolNrf
SAV:RESults:FORMat:SEARch                            #0478  SET 413164E0  GET 413164EC  P1_BoolNrf
SAV:RESults:FORMat:SEGMented                         #0479  SET 413164F8  GET 41316504  P1_BoolNrf
SAV:RESults:STARt                                    #0472  SET 41316448                P1_String
SAV:SETup                                            #0449                GET 4131610C
SAV:SETup:STARt                                      #0462  SET 413162BC                P1_Int32
SAV:WAVeform:FILEFormat                              #0467  SET 41316378  GET 41316384  P0_42B1CAD8
SAV:WAVeform:FORMat                                  #0467  SET 41316378  GET 41316384  P0_42B1CAD8
SAV:WAVeform:LENGth                                  #0468  SET 41316390  GET 413163A0  P0_42B1EC44
SAV:WAVeform:LENGth:MAX                              #0469  SET 413163AC  GET 413163BC  P1_BoolNrf
SAV:WAVeform:SEGMented                               #0470  SET 413163D0  GET 413163E0  P0_42B1CAAC
SAV:WAVeform:STARt                                   #0466  SET 41316358                P1_String
SAV:WMEMory:SOURce                                   #0464  SET 4131630C  GET 4131631C  P0_42B1A7DC
SAV:WMEMory:STARt                                    #0463  SET 413162E4                P1_Int32
SAVE:ARBitrary:STARt                                 #0471  SET 413163F4                P1_Int32
SAVE:COMPliance:USB:STARt                            #0459  SET 41316244                P1_Int32
SAVE:FILename                                        #0450  SET 41316124  GET 41316130  P1_String
SAVE:IMAGe:AREA                                      #0453  SET 41316174  GET 41316184  P0_42B1CB20
SAVE:IMAGe:FACTors                                   #0454  SET 41316198  GET 413161A8  P1_BoolNrf
SAVE:IMAGe:FILEFormat                                #0455  SET 413161BC  GET 413161C8  P0_42B1CB08
SAVE:IMAGe:FORMat                                    #0455  SET 413161BC  GET 413161C8  P0_42B1CB08
SAVE:IMAGe:IGColors                                  #0456  SET 413161D4  GET 413161E4  P1_BoolNrf
SAVE:IMAGe:INKSaver                                  #0456  SET 413161D4  GET 413161E4  P1_BoolNrf
SAVE:IMAGe:PALette                                   #0457  SET 413161F8  GET 41316208  P0_42B1CA94
SAVE:IMAGe:STARt                                     #0452  SET 41316154                P1_String
SAVE:LISTer:STARt                                    #0458  SET 4131621C                P1_Int32
SAVE:MASK:STARt                                      #0461  SET 41316294                P1_Int32
SAVE:MULTi:STARt                                     #0465  SET 41316330                P1_Int32
SAVE:POWer:STARt                                     #0460  SET 4131626C                P1_Int32
SAVE:PWD                                             #0451  SET 4131613C  GET 41316148  P1_String
SAVE:RESults:FORMat:CGRade                           #0477  SET 413164C8  GET 413164D4  P1_BoolNrf
SAVE:RESults:FORMat:CURSor                           #0473  SET 41316468  GET 41316474  P1_BoolNrf
SAVE:RESults:FORMat:HISTogram                        #0475  SET 41316498  GET 413164A4  P1_BoolNrf
SAVE:RESults:FORMat:MASK                             #0476  SET 413164B0  GET 413164BC  P1_BoolNrf
SAVE:RESults:FORMat:MEASurement                      #0474  SET 41316480  GET 4131648C  P1_BoolNrf
SAVE:RESults:FORMat:SEARch                           #0478  SET 413164E0  GET 413164EC  P1_BoolNrf
SAVE:RESults:FORMat:SEGMented                        #0479  SET 413164F8  GET 41316504  P1_BoolNrf
SAVE:RESults:STARt                                   #0472  SET 41316448                P1_String
SAVE:SETup                                           #0449                GET 4131610C
SAVE:SETup:STARt                                     #0462  SET 413162BC                P1_Int32
SAVE:WAVeform:FILEFormat                             #0467  SET 41316378  GET 41316384  P0_42B1CAD8
SAVE:WAVeform:FORMat                                 #0467  SET 41316378  GET 41316384  P0_42B1CAD8
SAVE:WAVeform:LENGth                                 #0468  SET 41316390  GET 413163A0  P0_42B1EC44
SAVE:WAVeform:LENGth:MAX                             #0469  SET 413163AC  GET 413163BC  P1_BoolNrf
SAVE:WAVeform:SEGMented                              #0470  SET 413163D0  GET 413163E0  P0_42B1CAAC
SAVE:WAVeform:STARt                                  #0466  SET 41316358                P1_String
SAVE:WMEMory:SOURce                                  #0464  SET 4131630C  GET 4131631C  P0_42B1A7DC
SAVE:WMEMory:STARt                                   #0463  SET 413162E4                P1_Int32
SBUS1:A429:AUTosetup                                 #0606  SET 4131910C
SBUS1:A429:BASe                                      #0605  SET 41319090  GET 413190D0  P0_42B1C734
SBUS1:A429:BAUDrate                                  #0610  SET 41319288  GET 413192D0  P1_Int32
SBUS1:A429:COUNt:ERRor                               #0619                GET 4131952C
SBUS1:A429:COUNt:RESet                               #0618  SET 4131951C
SBUS1:A429:COUNt:WORD                                #0620                GET 4131953C
SBUS1:A429:FORMat                                    #0608  SET 413191C0  GET 41319200  P0_42B1C31C
SBUS1:A429:SIGNal                                    #0611  SET 4131930C  GET 4131934C  P0_42B1C2DC
SBUS1:A429:SOURce                                    #0607  SET 41319144  GET 41319184  P0_42B1B288
SBUS1:A429:SPEed                                     #0609  SET 4131923C  GET 4131927C  P0_42B1C2FC
SBUS1:A429:TRIGger:LABel                             #0613  SET 413193D4  GET 41319434  P1_Int32
SBUS1:A429:TRIGger:PATTern:DATA                      #0615  SET 413194BC  GET 413194CC  P1_String
SBUS1:A429:TRIGger:PATTern:SDI                       #0616  SET 413194DC  GET 413194EC  P1_String
SBUS1:A429:TRIGger:PATTern:SSM                       #0617  SET 413194FC  GET 4131950C  P1_String
SBUS1:A429:TRIGger:RANGe                             #0614  SET 41319440  GET 413194A4  P1_Int32
SBUS1:A429:TRIGger:TYPE                              #0612  SET 41319388  GET 413193C8  P0_42B1C378
SBUS1:CAN:COUNt:ERRor                                #0503                GET 41316CE4
SBUS1:CAN:COUNt:OVERload                             #0504                GET 41316CF4
SBUS1:CAN:COUNt:RESet                                #0502  SET 41316CDC
SBUS1:CAN:COUNt:SPEC                                 #0507                GET 41316D24
SBUS1:CAN:COUNt:TOTal                                #0505                GET 41316D04
SBUS1:CAN:COUNt:UTILization                          #0506                GET 41316D14
SBUS1:CAN:DISPlay                                    #0485  SET 413166E8  GET 41316728  P0_42B1C970
SBUS1:CAN:FDSPoint                                   #0493  SET 41316A10  GET 41316A50  P0_42B1EC44
SBUS1:CAN:FDSTandard                                 #0494  SET 41316A8C  GET 41316ACC  P0_42B1C66C
SBUS1:CAN:SAMPlepoint                                #0492  SET 41316994  GET 413169D4  P0_42B1EC44
SBUS1:CAN:SIGNal:BAUDrate                            #0498  SET 41316B3C  GET 41316B84  P1_Int32
SBUS1:CAN:SIGNal:DEFinition                          #0500  SET 41316C14  GET 41316C54  P0_42B1CA38
SBUS1:CAN:SIGNal:FDBaudrate                          #0499  SET 41316B90  GET 41316BD8  P1_Int32
SBUS1:CAN:SOURce                                     #0501  SET 41316C90  GET 41316CD0  P0_42B1B288
SBUS1:CAN:TRIGger                                    #0483  SET 413165F0  GET 41316630  P0_42B1CA00
SBUS1:CAN:TRIGger:IDFilter                           #0484  SET 4131666C  GET 413166AC  P1_BoolNrf
SBUS1:CAN:TRIGger:PATTern:DATA                       #0486  SET 41316734  GET 41316744  P1_String
SBUS1:CAN:TRIGger:PATTern:DATA:DLC                   #0489  SET 4131687C  GET 413168BC  P0_42B1EC44
SBUS1:CAN:TRIGger:PATTern:DATA:LENGth                #0487  SET 41316784  GET 413167C4  P0_42B1EC44
SBUS1:CAN:TRIGger:PATTern:DATA:STARt                 #0488  SET 41316800  GET 41316840  P0_42B1EC44
SBUS1:CAN:TRIGger:PATTern:ID                         #0490  SET 413168C8  GET 413168D8  P1_String
SBUS1:CAN:TRIGger:PATTern:ID:MODE                    #0491  SET 41316918  GET 41316958  P0_42B1BC44
SBUS1:CAN:TRIGger:SYMBolic:MESSage                   #0495  SET 41316AD8  GET 41316AE8  P1_String
SBUS1:CAN:TRIGger:SYMBolic:SIGNal                    #0496  SET 41316AF8  GET 41316B08  P1_String
SBUS1:CAN:TRIGger:SYMBolic:VALue                     #0497  SET 41316B18  GET 41316B2C  P0_42B1EC44
SBUS1:CXPI:BAUDrate                                  #0667  SET 4131A4CC  GET 4131A50C  P0_42B1EC44
SBUS1:CXPI:PARity                                    #0668  SET 4131A548  GET 4131A588  P1_BoolNrf
SBUS1:CXPI:SOURce                                    #0665  SET 4131A3D4  GET 4131A414  P0_42B1B288
SBUS1:CXPI:TOLerance                                 #0666  SET 4131A450  GET 4131A490  P0_42B1EC44
SBUS1:CXPI:TRIGger                                   #0669  SET 4131A5C4  GET 4131A604  P0_42B1BF3C
SBUS1:CXPI:TRIGger:IDFilter                          #0670  SET 4131A640  GET 4131A680  P1_BoolNrf
SBUS1:CXPI:TRIGger:PATTern:DATA                      #0672  SET 4131A708  GET 4131A718  P1_String
SBUS1:CXPI:TRIGger:PATTern:DATA:LENGth               #0673  SET 4131A758  GET 4131A798  P0_42B1EC44
SBUS1:CXPI:TRIGger:PATTern:DATA:STARt                #0674  SET 4131A7D4  GET 4131A814  P0_42B1EC44
SBUS1:CXPI:TRIGger:PATTern:ID                        #0675  SET 4131A820  GET 4131A830  P1_String
SBUS1:CXPI:TRIGger:PATTern:INFO:CT                   #0678  SET 4131A8DC  GET 4131A8EC  P1_String
SBUS1:CXPI:TRIGger:PATTern:INFO:DLC                  #0676  SET 4131A870  GET 4131A8B0  P0_42B1EC44
SBUS1:CXPI:TRIGger:PATTern:INFO:NM                   #0677  SET 4131A8BC  GET 4131A8CC  P1_String
SBUS1:CXPI:TRIGger:PTYPe                             #0671  SET 4131A6BC  GET 4131A6FC  P1_BoolNrf
SBUS1:DISPlay                                        #0481  SET 41316524  GET 41316534  P1_BoolNrf
SBUS1:FLEXray:AUTosetup                              #0512  SET 41316EF8
SBUS1:FLEXray:BAUDrate                               #0510  SET 41316E2C  GET 41316E3C  P1_Int32
SBUS1:FLEXray:CHANnel                                #0511  SET 41316E7C  GET 41316EBC  P0_42B1C654
SBUS1:FLEXray:COUNt:ERRor                            #0514                GET 41316F10
SBUS1:FLEXray:COUNt:NULL                             #0515                GET 41316F1C
SBUS1:FLEXray:COUNt:RESet                            #0513  SET 41316F00
SBUS1:FLEXray:COUNt:SYNC                             #0517                GET 41316F3C
SBUS1:FLEXray:COUNt:TOTal                            #0516                GET 41316F2C
SBUS1:FLEXray:SOURce                                 #0509  SET 41316DE0  GET 41316E20  P0_42B1A6C8
SBUS1:FLEXray:TRIGger                                #0508  SET 41316D64  GET 41316DA4  P0_42B1C964
SBUS1:FLEXray:TRIGger:ERRor:TYPE                     #0525  SET 413171D0  GET 41317210  P0_42B1C8D4
SBUS1:FLEXray:TRIGger:EVENt:AUToset                  #0518  SET 41316F7C
SBUS1:FLEXray:TRIGger:EVENt:BSS:ID                   #0520  SET 41317000  GET 41317028  P0_42B1B9E8
SBUS1:FLEXray:TRIGger:EVENt:TYPE                     #0519  SET 41316FB4  GET 41316FF4  P0_42B1C944
SBUS1:FLEXray:TRIGger:FRAMe:CCBase                   #0521  SET 41317068  GET 413170A8  P0_42B1EC44
SBUS1:FLEXray:TRIGger:FRAMe:CCRepetition             #0522  SET 413170B4  GET 413170DC  P0_42B1B9E8
SBUS1:FLEXray:TRIGger:FRAMe:ID                       #0524  SET 41317168  GET 41317190  P0_42B1B9E8
SBUS1:FLEXray:TRIGger:FRAMe:TYPE                     #0523  SET 4131711C  GET 4131715C  P0_42B1C918
SBUS1:I2S:ALIGnment                                  #0588  SET 413189BC  GET 413189FC  P0_42B1C430
SBUS1:I2S:BASe                                       #0585  SET 41318848  GET 41318888  P0_42B1C734
SBUS1:I2S:CLOCk:SLOPe                                #0596  SET 41318D9C  GET 41318DDC  P0_42B1B2F0
SBUS1:I2S:RWIDth                                     #0587  SET 41318940  GET 41318980  P1_Int32
SBUS1:I2S:SOURce:CLOCk                               #0593  SET 41318C28  GET 41318C68  P0_42B1B288
SBUS1:I2S:SOURce:DATA                                #0595  SET 41318D20  GET 41318D60  P0_42B1B288
SBUS1:I2S:SOURce:WSELect                             #0594  SET 41318CA4  GET 41318CE4  P0_42B1B288
SBUS1:I2S:TRIGger                                    #0591  SET 41318B30  GET 41318B70  P0_42B1C3F8
SBUS1:I2S:TRIGger:AUDio                              #0590  SET 41318AB4  GET 41318AF4  P0_42B1BBAC
SBUS1:I2S:TRIGger:PATTern:DATA                       #0598  SET 41318E08  GET 41318E18  P1_String
SBUS1:I2S:TRIGger:PATTern:FORMat                     #0597  SET 41318DE8  GET 41318DF8  P0_42B1BA70
SBUS1:I2S:TRIGger:RANGe                              #0592  SET 41318B7C  GET 41318BE0  P1_Int32
SBUS1:I2S:TWIDth                                     #0586  SET 413188C4  GET 41318904  P1_Int32
SBUS1:I2S:WSLow                                      #0589  SET 41318A38  GET 41318A78  P0_42B1C410
SBUS1:IIC:ASIZe                                      #0526  SET 4131724C  GET 4131728C  P0_42B1C69C
SBUS1:IIC:SOURce:CLOCk                               #0530  SET 4131740C  GET 4131744C  P0_42B1B288
SBUS1:IIC:SOURce:DATA                                #0531  SET 41317488  GET 413174C8  P0_42B1B288
SBUS1:IIC:TRIGger:PATTern:ADDRess                    #0527  SET 41317298  GET 413172F8  P1_Int32
SBUS1:IIC:TRIGger:PATTern:DAT2                       #0529  SET 41317370  GET 413173D0  P1_Int32
SBUS1:IIC:TRIGger:PATTern:DATA                       #0528  SET 41317304  GET 41317364  P1_Int32
SBUS1:IIC:TRIGger:PATTern:DATA2                      #0529  SET 41317370  GET 413173D0  P1_Int32
SBUS1:IIC:TRIGger:QUALifier                          #0532  SET 41317504  GET 41317544  P0_42B1BBD0
SBUS1:IIC:TRIGger:TYPE                               #0533  SET 41317580  GET 413175C0  P0_42B1C8B4
SBUS1:LIN:DISPlay                                    #0536  SET 413176F4  GET 41317734  P0_42B1C77C
SBUS1:LIN:PARity                                     #0534  SET 413175FC  GET 4131763C  P1_BoolNrf
SBUS1:LIN:SAMP                                       #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS1:LIN:SAMPLELOCATION                             #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS1:LIN:SAMPLEPOINT                                #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS1:LIN:SIGNal:BAUDrate                            #0545  SET 41317948  GET 41317990  P1_Int32
SBUS1:LIN:SIGNal:DEFinition                          #0549  SET 41317A88  GET 41317AC8  P0_42B1C7F4
SBUS1:LIN:SOURce                                     #0539  SET 413177FC  GET 4131783C  P0_42B1B288
SBUS1:LIN:STANdard                                   #0540  SET 41317878  GET 413178B8  P0_42B1C79C
SBUS1:LIN:SYNCbreak                                  #0541  SET 413178C4  GET 413178D4  P1_Int16
SBUS1:LIN:TRIGger                                    #0535  SET 41317678  GET 413176B8  P0_42B1C7D4
SBUS1:LIN:TRIGger:ID                                 #0537  SET 41317740  GET 413177A0  P1_Int32
SBUS1:LIN:TRIGger:PATTern:DATA                       #0547  SET 413179BC  GET 413179CC  P1_String
SBUS1:LIN:TRIGger:PATTern:DATA:LENGth                #0548  SET 41317A0C  GET 41317A4C  P0_42B1EC44
SBUS1:LIN:TRIGger:PATTern:FORMat                     #0546  SET 4131799C  GET 413179AC  P0_42B1BA70
SBUS1:LIN:TRIGger:SYMBolic:FRAMe                     #0542  SET 413178E4  GET 413178F4  P1_String
SBUS1:LIN:TRIGger:SYMBolic:SIGNal                    #0543  SET 41317904  GET 41317914  P1_String
SBUS1:LIN:TRIGger:SYMBolic:VALue                     #0544  SET 41317924  GET 41317938  P0_42B1EC44
SBUS1:M1553:AUTosetup                                #0600  SET 41318ED4
SBUS1:M1553:BASe                                     #0599  SET 41318E58  GET 41318E98  P0_42B1C734
SBUS1:M1553:SOURce                                   #0601  SET 41318F0C  GET 41318F4C  P0_42B1B288
SBUS1:M1553:TRIGger:PATTern:DATA                     #0604  SET 41319040  GET 41319050  P1_String
SBUS1:M1553:TRIGger:RTA                              #0602  SET 41318F58  GET 41318FB8  P1_Int32
SBUS1:M1553:TRIGger:TYPE                             #0603  SET 41318FF4  GET 41319034  P0_42B1C3BC
SBUS1:MANChester:BASE                                #0691  SET 4131AEFC  GET 4131AF3C  P0_42B1C734
SBUS1:MANChester:BAUDrate                            #0680  SET 4131A9A8  GET 4131A9E8  P0_42B1EC44
SBUS1:MANChester:BITorder                            #0690  SET 4131AE80  GET 4131AEC0  P0_42B1C684
SBUS1:MANChester:DISPlay                             #0682  SET 4131AAA0  GET 4131AAE0  P0_42B1BED0
SBUS1:MANChester:DSIZe                               #0687  SET 4131AD0C  GET 4131AD4C  P0_42B1EC44
SBUS1:MANChester:HSIZe                               #0685  SET 4131AC14  GET 4131AC54  P0_42B1EC44
SBUS1:MANChester:IDLE:BITS                           #0692  SET 4131AF78  GET 4131AFB8  P0_42B1EC44
SBUS1:MANChester:LOGic                               #0689  SET 4131AE04  GET 4131AE44  P0_42B1BEB8
SBUS1:MANChester:SOURce                              #0679  SET 4131A92C  GET 4131A96C  P0_42B1B288
SBUS1:MANChester:SSIZe                               #0684  SET 4131AB98  GET 4131ABD8  P0_42B1EC44
SBUS1:MANChester:STARt                               #0683  SET 4131AB1C  GET 4131AB5C  P0_42B1EC44
SBUS1:MANChester:TOLerance                           #0681  SET 4131AA24  GET 4131AA64  P0_42B1EC44
SBUS1:MANChester:TRIGger                             #0693  SET 4131AFF4  GET 4131B034  P0_42B1BEA0
SBUS1:MANChester:TRIGger:PATTern:VALue:DATA          #0694  SET 4131B040  GET 4131B050  P1_String
SBUS1:MANChester:TRIGger:PATTern:VALue:WIDTh         #0695  SET 4131B090  GET 4131B0D0  P1_Int32
SBUS1:MANChester:TSIZe                               #0688  SET 4131AD88  GET 4131ADC8  P0_42B1EC44
SBUS1:MANChester:WSIZe                               #0686  SET 4131AC90  GET 4131ACD0  P0_42B1EC44
SBUS1:MODE                                           #0482  SET 41316574  GET 413165B4  P0_42B1C710
SBUS1:NRZ:BASE                                       #0707  SET 4131B660  GET 4131B6A0  P0_42B1C734
SBUS1:NRZ:BAUDrate                                   #0697  SET 4131B188  GET 4131B1C8  P0_42B1EC44
SBUS1:NRZ:BITorder                                   #0706  SET 4131B5E4  GET 4131B624  P0_42B1C684
SBUS1:NRZ:DISPlay                                    #0698  SET 4131B204  GET 4131B244  P0_42B1BED0
SBUS1:NRZ:DSIZe                                      #0702  SET 4131B3F4  GET 4131B434  P0_42B1EC44
SBUS1:NRZ:FSIZe                                      #0704  SET 4131B4EC  GET 4131B52C  P0_42B1EC44
SBUS1:NRZ:HSIZe                                      #0700  SET 4131B2FC  GET 4131B33C  P0_42B1EC44
SBUS1:NRZ:IDLE:BITS                                  #0709  SET 4131B758  GET 4131B798  P0_42B1EC44
SBUS1:NRZ:IDLE:STATe                                 #0708  SET 4131B6DC  GET 4131B71C  P0_42B1BE74
SBUS1:NRZ:LOGic                                      #0705  SET 4131B568  GET 4131B5A8  P0_42B1BE80
SBUS1:NRZ:SOURce                                     #0696  SET 4131B10C  GET 4131B14C  P0_42B1B288
SBUS1:NRZ:STARt                                      #0699  SET 4131B280  GET 4131B2C0  P0_42B1EC44
SBUS1:NRZ:TRIGger                                    #0710  SET 4131B7D4  GET 4131B814  P0_42B1BE5C
SBUS1:NRZ:TRIGger:PATTern:VALue:DATA                 #0711  SET 4131B820  GET 4131B830  P1_String
SBUS1:NRZ:TRIGger:PATTern:VALue:WIDTh                #0712  SET 4131B870  GET 4131B8B0  P1_Int32
SBUS1:NRZ:TSIZe                                      #0703  SET 4131B470  GET 4131B4B0  P0_42B1EC44
SBUS1:NRZ:WSIZe                                      #0701  SET 4131B378  GET 4131B3B8  P0_42B1EC44
SBUS1:SENT:CLOCk                                     #0645  SET 41319CE4  GET 41319D24  P1_Float64
SBUS1:SENT:CRC                                       #0650  SET 41319F0C  GET 41319F4C  P0_42B1C004
SBUS1:SENT:DISPlay                                   #0649  SET 41319E90  GET 41319ED0  P0_42B1C024
SBUS1:SENT:FORMat                                    #0651  SET 41319F88  GET 41319FC8  P0_42B1BFEC
SBUS1:SENT:IDLE                                      #0646  SET 41319D60  GET 41319DA0  P0_42B1C050
SBUS1:SENT:LENGth                                    #0647  SET 41319DDC  GET 41319E1C  P0_42B1EC44
SBUS1:SENT:PPULse                                    #0648  SET 41319E28  GET 41319E50  P0_42B1C044
SBUS1:SENT:SIGN1:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN1:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN1:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN1:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN1:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN1:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGN2:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN2:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN2:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN2:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN2:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN2:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGN3:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN3:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN3:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN3:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN3:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN3:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGN4:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN4:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN4:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN4:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN4:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN4:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGN5:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN5:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN5:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN5:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN5:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN5:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGN6:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN6:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN6:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN6:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN6:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN6:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGN:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGN:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGN:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGN:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGN:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGN:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL1:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL1:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL1:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL1:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL1:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL1:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL2:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL2:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL2:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL2:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL2:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL2:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL3:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL3:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL3:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL3:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL3:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL3:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL4:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL4:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL4:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL4:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL4:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL4:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL5:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL5:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL5:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL5:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL5:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL5:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL6:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL6:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL6:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL6:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL6:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL6:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SIGNAL:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS1:SENT:SIGNAL:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS1:SENT:SIGNAL:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS1:SENT:SIGNAL:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS1:SENT:SIGNAL:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS1:SENT:SIGNAL:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS1:SENT:SOURce                                    #0644  SET 41319C68  GET 41319CA8  P0_42B1B288
SBUS1:SENT:TOLerance                                 #0652  SET 4131A004  GET 4131A044  P0_42B1EC44
SBUS1:SENT:TRIGger                                   #0659  SET 4131A148  GET 4131A188  P0_42B1BFA4
SBUS1:SENT:TRIGger:FAST:DATA                         #0664  SET 4131A384  GET 4131A394  P1_String
SBUS1:SENT:TRIGger:SLOW:DATA                         #0663  SET 4131A338  GET 4131A378  P0_42B1EC44
SBUS1:SENT:TRIGger:SLOW:ID                           #0661  SET 4131A240  GET 4131A280  P0_42B1EC44
SBUS1:SENT:TRIGger:SLOW:ILENgth                      #0662  SET 4131A2BC  GET 4131A2FC  P0_42B1BF54
SBUS1:SENT:TRIGger:TOLerance                         #0660  SET 4131A1C4  GET 4131A204  P0_42B1EC44
SBUS1:SETup                                          #0480                GET 41316510
SBUS1:SPI:BITorder                                   #0552  SET 41317BFC  GET 41317C3C  P0_42B1C684
SBUS1:SPI:CLOCk:SLOPe                                #0557  SET 41317E68  GET 41317EA8  P0_42B1B2F0
SBUS1:SPI:CLOCk:TIMeout                              #0558  SET 41317EE4  GET 41317F24  P1_Float64
SBUS1:SPI:DELay                                      #0564  SET 413180E4  GET 4131810C  P0_42B1C63C
SBUS1:SPI:FRAMing                                    #0550  SET 41317B04  GET 41317B44  P0_42B1C764
SBUS1:SPI:SOURce:CLOCk                               #0553  SET 41317C78  GET 41317CB8  P0_42B1B288
SBUS1:SPI:SOURce:DATA                                #0554  SET 41317CF4  GET 41317D34  P0_42B1B288
SBUS1:SPI:SOURce:FRAMe                               #0556  SET 41317DEC  GET 41317E2C  P0_42B1B288
SBUS1:SPI:SOURce:MISO                                #0555  SET 41317D70  GET 41317DB0  P0_42B1B288
SBUS1:SPI:SOURce:MOSI                                #0554  SET 41317CF4  GET 41317D34  P0_42B1B288
SBUS1:SPI:TRIGger:PATTern:MISO:DATA                  #0561  SET 41317FCC  GET 41317FDC  P1_String
SBUS1:SPI:TRIGger:PATTern:MISO:WIDTh                 #0562  SET 4131801C  GET 4131805C  P1_Int32
SBUS1:SPI:TRIGger:PATTern:MOSI:DATA                  #0559  SET 41317F30  GET 41317F40  P1_String
SBUS1:SPI:TRIGger:PATTern:MOSI:WIDTh                 #0560  SET 41317F80  GET 41317FC0  P1_Int32
SBUS1:SPI:TRIGger:TYPE                               #0563  SET 41318098  GET 413180D8  P0_42B1C740
SBUS1:SPI:TRUNcate                                   #0565  SET 4131811C  GET 41318144  P0_42B1C63C
SBUS1:SPI:WIDTh                                      #0551  SET 41317B80  GET 41317BC0  P1_Int32
SBUS1:UART:BASe                                      #0566  SET 41318184  GET 413181C4  P0_42B1C734
SBUS1:UART:BAUDrate                                  #0576  SET 41318438  GET 41318480  P1_Int32
SBUS1:UART:BITorder                                  #0578  SET 41318538  GET 41318578  P0_42B1C684
SBUS1:UART:COUNt:ERRor                               #0569                GET 41318218
SBUS1:UART:COUNt:RESet                               #0568  SET 41318208
SBUS1:UART:COUNt:RXFRames                            #0571                GET 41318238
SBUS1:UART:COUNt:TXFRames                            #0570                GET 41318228
SBUS1:UART:FRAMing                                   #0567  SET 413181D0  GET 413181F8  P0_42B1C4FC
SBUS1:UART:PARity                                    #0575  SET 413183EC  GET 4131842C  P0_42B1C4F0
SBUS1:UART:POLarity                                  #0577  SET 413184BC  GET 413184FC  P0_42B1C4D0
SBUS1:UART:SOURce:RX                                 #0573  SET 413182F4  GET 41318334  P0_42B1C634
SBUS1:UART:SOURce:TX                                 #0572  SET 41318278  GET 413182B8  P0_42B1C634
SBUS1:UART:TRIGger:BASe                              #0581  SET 413186AC  GET 413186EC  P0_42B1B4F4
SBUS1:UART:TRIGger:BURSt                             #0584  SET 413187E0  GET 41318808  P0_42B1C444
SBUS1:UART:TRIGger:DATA                              #0582  SET 413186F8  GET 41318758  P1_Int32
SBUS1:UART:TRIGger:IDLe                              #0583  SET 41318794  GET 413187D4  P1_Float64
SBUS1:UART:TRIGger:QUALifier                         #0580  SET 41318630  GET 41318670  P0_42B1C468
SBUS1:UART:TRIGger:TYPE                              #0579  SET 413185B4  GET 413185F4  P0_42B1C4C4
SBUS1:UART:WIDTh                                     #0574  SET 41318370  GET 413183B0  P0_42B1EC44
SBUS1:USB:AUTosetup                                  #0624  SET 413196F0
SBUS1:USB:BASE                                       #0623  SET 41319674  GET 413196B4  P0_42B1C230
SBUS1:USB:SOURce:DIFFerential                        #0627  SET 41319820  GET 41319860  P0_42B1AB64
SBUS1:USB:SOURce:DMINus                              #0625  SET 41319728  GET 41319768  P0_42B1C220
SBUS1:USB:SOURce:DPLus                               #0626  SET 413197A4  GET 413197E4  P0_42B1C220
SBUS1:USB:SPEed                                      #0621  SET 4131957C  GET 413195BC  P0_42B1C2BC
SBUS1:USB:TRIGger                                    #0622  SET 413195F8  GET 41319638  P0_42B1C29C
SBUS1:USB:TRIGger:ADDRess                            #0635  SET 41319B18  GET 41319B28  P1_String
SBUS1:USB:TRIGger:CRC                                #0637  SET 41319B58  GET 41319B68  P1_String
SBUS1:USB:TRIGger:DATA                               #0632  SET 41319A5C  GET 41319A6C  P1_String
SBUS1:USB:TRIGger:DATA:LENGth                        #0633  SET 41319AAC  GET 41319AEC  P0_42B1EC44
SBUS1:USB:TRIGger:ENDPoint                           #0636  SET 41319B38  GET 41319B48  P1_String
SBUS1:USB:TRIGger:ET                                 #0643  SET 41319C18  GET 41319C28  P1_String
SBUS1:USB:TRIGger:FRAMe                              #0638  SET 41319B78  GET 41319B88  P1_String
SBUS1:USB:TRIGger:HADDress                           #0639  SET 41319B98  GET 41319BA8  P1_String
SBUS1:USB:TRIGger:PCHeck                             #0634  SET 41319AF8  GET 41319B08  P1_String
SBUS1:USB:TRIGger:PID:DATA                           #0629  SET 41319918  GET 41319958  P0_42B1C0BC
SBUS1:USB:TRIGger:PID:HANDshake                      #0630  SET 41319994  GET 413199D4  P0_42B1C098
SBUS1:USB:TRIGger:PID:SPECial                        #0631  SET 41319A10  GET 41319A50  P0_42B1C074
SBUS1:USB:TRIGger:PID:TOKen                          #0628  SET 4131989C  GET 413198DC  P0_42B1C0E0
SBUS1:USB:TRIGger:PORT                               #0641  SET 41319BD8  GET 41319BE8  P1_String
SBUS1:USB:TRIGger:SC                                 #0640  SET 41319BB8  GET 41319BC8  P1_String
SBUS1:USB:TRIGger:SEU                                #0642  SET 41319BF8  GET 41319C08  P1_String
SBUS1:USBPd:SOURce                                   #0713  SET 4131B8EC  GET 4131B92C  P0_42B1B288
SBUS1:USBPd:TRIGger                                  #0714  SET 4131B968  GET 4131B9A8  P0_42B1BE44
SBUS1:USBPd:TRIGger:HEADer                           #0715  SET 4131B9E4  GET 4131BA24  P0_42B1BDF0
SBUS1:USBPd:TRIGger:HEADer:CMESsage                  #0716  SET 4131BA60  GET 4131BAA0  P0_42B1BDCC
SBUS1:USBPd:TRIGger:HEADer:DMESsage                  #0717  SET 4131BADC  GET 4131BB1C  P0_42B1BD54
SBUS1:USBPd:TRIGger:HEADer:EMESsage                  #0718  SET 4131BB58  GET 4131BB98  P0_42B1BD18
SBUS1:USBPd:TRIGger:HEADer:QUALifier                 #0719  SET 4131BBD4  GET 4131BC14  P0_42B1BCB8
SBUS1:USBPd:TRIGger:HEADer:VALue                     #0720  SET 4131BC20  GET 4131BC30  P1_String
SBUS1:VIEW                                           #0481  SET 41316524  GET 41316534  P1_BoolNrf
SBUS2:A429:AUTosetup                                 #0606  SET 4131910C
SBUS2:A429:BASe                                      #0605  SET 41319090  GET 413190D0  P0_42B1C734
SBUS2:A429:BAUDrate                                  #0610  SET 41319288  GET 413192D0  P1_Int32
SBUS2:A429:COUNt:ERRor                               #0619                GET 4131952C
SBUS2:A429:COUNt:RESet                               #0618  SET 4131951C
SBUS2:A429:COUNt:WORD                                #0620                GET 4131953C
SBUS2:A429:FORMat                                    #0608  SET 413191C0  GET 41319200  P0_42B1C31C
SBUS2:A429:SIGNal                                    #0611  SET 4131930C  GET 4131934C  P0_42B1C2DC
SBUS2:A429:SOURce                                    #0607  SET 41319144  GET 41319184  P0_42B1B288
SBUS2:A429:SPEed                                     #0609  SET 4131923C  GET 4131927C  P0_42B1C2FC
SBUS2:A429:TRIGger:LABel                             #0613  SET 413193D4  GET 41319434  P1_Int32
SBUS2:A429:TRIGger:PATTern:DATA                      #0615  SET 413194BC  GET 413194CC  P1_String
SBUS2:A429:TRIGger:PATTern:SDI                       #0616  SET 413194DC  GET 413194EC  P1_String
SBUS2:A429:TRIGger:PATTern:SSM                       #0617  SET 413194FC  GET 4131950C  P1_String
SBUS2:A429:TRIGger:RANGe                             #0614  SET 41319440  GET 413194A4  P1_Int32
SBUS2:A429:TRIGger:TYPE                              #0612  SET 41319388  GET 413193C8  P0_42B1C378
SBUS2:CAN:COUNt:ERRor                                #0503                GET 41316CE4
SBUS2:CAN:COUNt:OVERload                             #0504                GET 41316CF4
SBUS2:CAN:COUNt:RESet                                #0502  SET 41316CDC
SBUS2:CAN:COUNt:SPEC                                 #0507                GET 41316D24
SBUS2:CAN:COUNt:TOTal                                #0505                GET 41316D04
SBUS2:CAN:COUNt:UTILization                          #0506                GET 41316D14
SBUS2:CAN:DISPlay                                    #0485  SET 413166E8  GET 41316728  P0_42B1C970
SBUS2:CAN:FDSPoint                                   #0493  SET 41316A10  GET 41316A50  P0_42B1EC44
SBUS2:CAN:FDSTandard                                 #0494  SET 41316A8C  GET 41316ACC  P0_42B1C66C
SBUS2:CAN:SAMPlepoint                                #0492  SET 41316994  GET 413169D4  P0_42B1EC44
SBUS2:CAN:SIGNal:BAUDrate                            #0498  SET 41316B3C  GET 41316B84  P1_Int32
SBUS2:CAN:SIGNal:DEFinition                          #0500  SET 41316C14  GET 41316C54  P0_42B1CA38
SBUS2:CAN:SIGNal:FDBaudrate                          #0499  SET 41316B90  GET 41316BD8  P1_Int32
SBUS2:CAN:SOURce                                     #0501  SET 41316C90  GET 41316CD0  P0_42B1B288
SBUS2:CAN:TRIGger                                    #0483  SET 413165F0  GET 41316630  P0_42B1CA00
SBUS2:CAN:TRIGger:IDFilter                           #0484  SET 4131666C  GET 413166AC  P1_BoolNrf
SBUS2:CAN:TRIGger:PATTern:DATA                       #0486  SET 41316734  GET 41316744  P1_String
SBUS2:CAN:TRIGger:PATTern:DATA:DLC                   #0489  SET 4131687C  GET 413168BC  P0_42B1EC44
SBUS2:CAN:TRIGger:PATTern:DATA:LENGth                #0487  SET 41316784  GET 413167C4  P0_42B1EC44
SBUS2:CAN:TRIGger:PATTern:DATA:STARt                 #0488  SET 41316800  GET 41316840  P0_42B1EC44
SBUS2:CAN:TRIGger:PATTern:ID                         #0490  SET 413168C8  GET 413168D8  P1_String
SBUS2:CAN:TRIGger:PATTern:ID:MODE                    #0491  SET 41316918  GET 41316958  P0_42B1BC44
SBUS2:CAN:TRIGger:SYMBolic:MESSage                   #0495  SET 41316AD8  GET 41316AE8  P1_String
SBUS2:CAN:TRIGger:SYMBolic:SIGNal                    #0496  SET 41316AF8  GET 41316B08  P1_String
SBUS2:CAN:TRIGger:SYMBolic:VALue                     #0497  SET 41316B18  GET 41316B2C  P0_42B1EC44
SBUS2:CXPI:BAUDrate                                  #0667  SET 4131A4CC  GET 4131A50C  P0_42B1EC44
SBUS2:CXPI:PARity                                    #0668  SET 4131A548  GET 4131A588  P1_BoolNrf
SBUS2:CXPI:SOURce                                    #0665  SET 4131A3D4  GET 4131A414  P0_42B1B288
SBUS2:CXPI:TOLerance                                 #0666  SET 4131A450  GET 4131A490  P0_42B1EC44
SBUS2:CXPI:TRIGger                                   #0669  SET 4131A5C4  GET 4131A604  P0_42B1BF3C
SBUS2:CXPI:TRIGger:IDFilter                          #0670  SET 4131A640  GET 4131A680  P1_BoolNrf
SBUS2:CXPI:TRIGger:PATTern:DATA                      #0672  SET 4131A708  GET 4131A718  P1_String
SBUS2:CXPI:TRIGger:PATTern:DATA:LENGth               #0673  SET 4131A758  GET 4131A798  P0_42B1EC44
SBUS2:CXPI:TRIGger:PATTern:DATA:STARt                #0674  SET 4131A7D4  GET 4131A814  P0_42B1EC44
SBUS2:CXPI:TRIGger:PATTern:ID                        #0675  SET 4131A820  GET 4131A830  P1_String
SBUS2:CXPI:TRIGger:PATTern:INFO:CT                   #0678  SET 4131A8DC  GET 4131A8EC  P1_String
SBUS2:CXPI:TRIGger:PATTern:INFO:DLC                  #0676  SET 4131A870  GET 4131A8B0  P0_42B1EC44
SBUS2:CXPI:TRIGger:PATTern:INFO:NM                   #0677  SET 4131A8BC  GET 4131A8CC  P1_String
SBUS2:CXPI:TRIGger:PTYPe                             #0671  SET 4131A6BC  GET 4131A6FC  P1_BoolNrf
SBUS2:DISPlay                                        #0481  SET 41316524  GET 41316534  P1_BoolNrf
SBUS2:FLEXray:AUTosetup                              #0512  SET 41316EF8
SBUS2:FLEXray:BAUDrate                               #0510  SET 41316E2C  GET 41316E3C  P1_Int32
SBUS2:FLEXray:CHANnel                                #0511  SET 41316E7C  GET 41316EBC  P0_42B1C654
SBUS2:FLEXray:COUNt:ERRor                            #0514                GET 41316F10
SBUS2:FLEXray:COUNt:NULL                             #0515                GET 41316F1C
SBUS2:FLEXray:COUNt:RESet                            #0513  SET 41316F00
SBUS2:FLEXray:COUNt:SYNC                             #0517                GET 41316F3C
SBUS2:FLEXray:COUNt:TOTal                            #0516                GET 41316F2C
SBUS2:FLEXray:SOURce                                 #0509  SET 41316DE0  GET 41316E20  P0_42B1A6C8
SBUS2:FLEXray:TRIGger                                #0508  SET 41316D64  GET 41316DA4  P0_42B1C964
SBUS2:FLEXray:TRIGger:ERRor:TYPE                     #0525  SET 413171D0  GET 41317210  P0_42B1C8D4
SBUS2:FLEXray:TRIGger:EVENt:AUToset                  #0518  SET 41316F7C
SBUS2:FLEXray:TRIGger:EVENt:BSS:ID                   #0520  SET 41317000  GET 41317028  P0_42B1B9E8
SBUS2:FLEXray:TRIGger:EVENt:TYPE                     #0519  SET 41316FB4  GET 41316FF4  P0_42B1C944
SBUS2:FLEXray:TRIGger:FRAMe:CCBase                   #0521  SET 41317068  GET 413170A8  P0_42B1EC44
SBUS2:FLEXray:TRIGger:FRAMe:CCRepetition             #0522  SET 413170B4  GET 413170DC  P0_42B1B9E8
SBUS2:FLEXray:TRIGger:FRAMe:ID                       #0524  SET 41317168  GET 41317190  P0_42B1B9E8
SBUS2:FLEXray:TRIGger:FRAMe:TYPE                     #0523  SET 4131711C  GET 4131715C  P0_42B1C918
SBUS2:I2S:ALIGnment                                  #0588  SET 413189BC  GET 413189FC  P0_42B1C430
SBUS2:I2S:BASe                                       #0585  SET 41318848  GET 41318888  P0_42B1C734
SBUS2:I2S:CLOCk:SLOPe                                #0596  SET 41318D9C  GET 41318DDC  P0_42B1B2F0
SBUS2:I2S:RWIDth                                     #0587  SET 41318940  GET 41318980  P1_Int32
SBUS2:I2S:SOURce:CLOCk                               #0593  SET 41318C28  GET 41318C68  P0_42B1B288
SBUS2:I2S:SOURce:DATA                                #0595  SET 41318D20  GET 41318D60  P0_42B1B288
SBUS2:I2S:SOURce:WSELect                             #0594  SET 41318CA4  GET 41318CE4  P0_42B1B288
SBUS2:I2S:TRIGger                                    #0591  SET 41318B30  GET 41318B70  P0_42B1C3F8
SBUS2:I2S:TRIGger:AUDio                              #0590  SET 41318AB4  GET 41318AF4  P0_42B1BBAC
SBUS2:I2S:TRIGger:PATTern:DATA                       #0598  SET 41318E08  GET 41318E18  P1_String
SBUS2:I2S:TRIGger:PATTern:FORMat                     #0597  SET 41318DE8  GET 41318DF8  P0_42B1BA70
SBUS2:I2S:TRIGger:RANGe                              #0592  SET 41318B7C  GET 41318BE0  P1_Int32
SBUS2:I2S:TWIDth                                     #0586  SET 413188C4  GET 41318904  P1_Int32
SBUS2:I2S:WSLow                                      #0589  SET 41318A38  GET 41318A78  P0_42B1C410
SBUS2:IIC:ASIZe                                      #0526  SET 4131724C  GET 4131728C  P0_42B1C69C
SBUS2:IIC:SOURce:CLOCk                               #0530  SET 4131740C  GET 4131744C  P0_42B1B288
SBUS2:IIC:SOURce:DATA                                #0531  SET 41317488  GET 413174C8  P0_42B1B288
SBUS2:IIC:TRIGger:PATTern:ADDRess                    #0527  SET 41317298  GET 413172F8  P1_Int32
SBUS2:IIC:TRIGger:PATTern:DAT2                       #0529  SET 41317370  GET 413173D0  P1_Int32
SBUS2:IIC:TRIGger:PATTern:DATA                       #0528  SET 41317304  GET 41317364  P1_Int32
SBUS2:IIC:TRIGger:PATTern:DATA2                      #0529  SET 41317370  GET 413173D0  P1_Int32
SBUS2:IIC:TRIGger:QUALifier                          #0532  SET 41317504  GET 41317544  P0_42B1BBD0
SBUS2:IIC:TRIGger:TYPE                               #0533  SET 41317580  GET 413175C0  P0_42B1C8B4
SBUS2:LIN:DISPlay                                    #0536  SET 413176F4  GET 41317734  P0_42B1C77C
SBUS2:LIN:PARity                                     #0534  SET 413175FC  GET 4131763C  P1_BoolNrf
SBUS2:LIN:SAMP                                       #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS2:LIN:SAMPLELOCATION                             #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS2:LIN:SAMPLEPOINT                                #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS2:LIN:SIGNal:BAUDrate                            #0545  SET 41317948  GET 41317990  P1_Int32
SBUS2:LIN:SIGNal:DEFinition                          #0549  SET 41317A88  GET 41317AC8  P0_42B1C7F4
SBUS2:LIN:SOURce                                     #0539  SET 413177FC  GET 4131783C  P0_42B1B288
SBUS2:LIN:STANdard                                   #0540  SET 41317878  GET 413178B8  P0_42B1C79C
SBUS2:LIN:SYNCbreak                                  #0541  SET 413178C4  GET 413178D4  P1_Int16
SBUS2:LIN:TRIGger                                    #0535  SET 41317678  GET 413176B8  P0_42B1C7D4
SBUS2:LIN:TRIGger:ID                                 #0537  SET 41317740  GET 413177A0  P1_Int32
SBUS2:LIN:TRIGger:PATTern:DATA                       #0547  SET 413179BC  GET 413179CC  P1_String
SBUS2:LIN:TRIGger:PATTern:DATA:LENGth                #0548  SET 41317A0C  GET 41317A4C  P0_42B1EC44
SBUS2:LIN:TRIGger:PATTern:FORMat                     #0546  SET 4131799C  GET 413179AC  P0_42B1BA70
SBUS2:LIN:TRIGger:SYMBolic:FRAMe                     #0542  SET 413178E4  GET 413178F4  P1_String
SBUS2:LIN:TRIGger:SYMBolic:SIGNal                    #0543  SET 41317904  GET 41317914  P1_String
SBUS2:LIN:TRIGger:SYMBolic:VALue                     #0544  SET 41317924  GET 41317938  P0_42B1EC44
SBUS2:M1553:AUTosetup                                #0600  SET 41318ED4
SBUS2:M1553:BASe                                     #0599  SET 41318E58  GET 41318E98  P0_42B1C734
SBUS2:M1553:SOURce                                   #0601  SET 41318F0C  GET 41318F4C  P0_42B1B288
SBUS2:M1553:TRIGger:PATTern:DATA                     #0604  SET 41319040  GET 41319050  P1_String
SBUS2:M1553:TRIGger:RTA                              #0602  SET 41318F58  GET 41318FB8  P1_Int32
SBUS2:M1553:TRIGger:TYPE                             #0603  SET 41318FF4  GET 41319034  P0_42B1C3BC
SBUS2:MANChester:BASE                                #0691  SET 4131AEFC  GET 4131AF3C  P0_42B1C734
SBUS2:MANChester:BAUDrate                            #0680  SET 4131A9A8  GET 4131A9E8  P0_42B1EC44
SBUS2:MANChester:BITorder                            #0690  SET 4131AE80  GET 4131AEC0  P0_42B1C684
SBUS2:MANChester:DISPlay                             #0682  SET 4131AAA0  GET 4131AAE0  P0_42B1BED0
SBUS2:MANChester:DSIZe                               #0687  SET 4131AD0C  GET 4131AD4C  P0_42B1EC44
SBUS2:MANChester:HSIZe                               #0685  SET 4131AC14  GET 4131AC54  P0_42B1EC44
SBUS2:MANChester:IDLE:BITS                           #0692  SET 4131AF78  GET 4131AFB8  P0_42B1EC44
SBUS2:MANChester:LOGic                               #0689  SET 4131AE04  GET 4131AE44  P0_42B1BEB8
SBUS2:MANChester:SOURce                              #0679  SET 4131A92C  GET 4131A96C  P0_42B1B288
SBUS2:MANChester:SSIZe                               #0684  SET 4131AB98  GET 4131ABD8  P0_42B1EC44
SBUS2:MANChester:STARt                               #0683  SET 4131AB1C  GET 4131AB5C  P0_42B1EC44
SBUS2:MANChester:TOLerance                           #0681  SET 4131AA24  GET 4131AA64  P0_42B1EC44
SBUS2:MANChester:TRIGger                             #0693  SET 4131AFF4  GET 4131B034  P0_42B1BEA0
SBUS2:MANChester:TRIGger:PATTern:VALue:DATA          #0694  SET 4131B040  GET 4131B050  P1_String
SBUS2:MANChester:TRIGger:PATTern:VALue:WIDTh         #0695  SET 4131B090  GET 4131B0D0  P1_Int32
SBUS2:MANChester:TSIZe                               #0688  SET 4131AD88  GET 4131ADC8  P0_42B1EC44
SBUS2:MANChester:WSIZe                               #0686  SET 4131AC90  GET 4131ACD0  P0_42B1EC44
SBUS2:MODE                                           #0482  SET 41316574  GET 413165B4  P0_42B1C710
SBUS2:NRZ:BASE                                       #0707  SET 4131B660  GET 4131B6A0  P0_42B1C734
SBUS2:NRZ:BAUDrate                                   #0697  SET 4131B188  GET 4131B1C8  P0_42B1EC44
SBUS2:NRZ:BITorder                                   #0706  SET 4131B5E4  GET 4131B624  P0_42B1C684
SBUS2:NRZ:DISPlay                                    #0698  SET 4131B204  GET 4131B244  P0_42B1BED0
SBUS2:NRZ:DSIZe                                      #0702  SET 4131B3F4  GET 4131B434  P0_42B1EC44
SBUS2:NRZ:FSIZe                                      #0704  SET 4131B4EC  GET 4131B52C  P0_42B1EC44
SBUS2:NRZ:HSIZe                                      #0700  SET 4131B2FC  GET 4131B33C  P0_42B1EC44
SBUS2:NRZ:IDLE:BITS                                  #0709  SET 4131B758  GET 4131B798  P0_42B1EC44
SBUS2:NRZ:IDLE:STATe                                 #0708  SET 4131B6DC  GET 4131B71C  P0_42B1BE74
SBUS2:NRZ:LOGic                                      #0705  SET 4131B568  GET 4131B5A8  P0_42B1BE80
SBUS2:NRZ:SOURce                                     #0696  SET 4131B10C  GET 4131B14C  P0_42B1B288
SBUS2:NRZ:STARt                                      #0699  SET 4131B280  GET 4131B2C0  P0_42B1EC44
SBUS2:NRZ:TRIGger                                    #0710  SET 4131B7D4  GET 4131B814  P0_42B1BE5C
SBUS2:NRZ:TRIGger:PATTern:VALue:DATA                 #0711  SET 4131B820  GET 4131B830  P1_String
SBUS2:NRZ:TRIGger:PATTern:VALue:WIDTh                #0712  SET 4131B870  GET 4131B8B0  P1_Int32
SBUS2:NRZ:TSIZe                                      #0703  SET 4131B470  GET 4131B4B0  P0_42B1EC44
SBUS2:NRZ:WSIZe                                      #0701  SET 4131B378  GET 4131B3B8  P0_42B1EC44
SBUS2:SENT:CLOCk                                     #0645  SET 41319CE4  GET 41319D24  P1_Float64
SBUS2:SENT:CRC                                       #0650  SET 41319F0C  GET 41319F4C  P0_42B1C004
SBUS2:SENT:DISPlay                                   #0649  SET 41319E90  GET 41319ED0  P0_42B1C024
SBUS2:SENT:FORMat                                    #0651  SET 41319F88  GET 41319FC8  P0_42B1BFEC
SBUS2:SENT:IDLE                                      #0646  SET 41319D60  GET 41319DA0  P0_42B1C050
SBUS2:SENT:LENGth                                    #0647  SET 41319DDC  GET 41319E1C  P0_42B1EC44
SBUS2:SENT:PPULse                                    #0648  SET 41319E28  GET 41319E50  P0_42B1C044
SBUS2:SENT:SIGN1:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN1:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN1:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN1:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN1:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN1:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGN2:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN2:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN2:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN2:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN2:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN2:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGN3:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN3:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN3:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN3:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN3:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN3:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGN4:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN4:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN4:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN4:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN4:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN4:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGN5:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN5:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN5:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN5:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN5:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN5:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGN6:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN6:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN6:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN6:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN6:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN6:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGN:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGN:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGN:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGN:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGN:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGN:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL1:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL1:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL1:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL1:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL1:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL1:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL2:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL2:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL2:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL2:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL2:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL2:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL3:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL3:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL3:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL3:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL3:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL3:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL4:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL4:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL4:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL4:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL4:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL4:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL5:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL5:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL5:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL5:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL5:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL5:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL6:DISPlay                           #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL6:LENGth                            #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL6:MULTiplier                        #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL6:OFFSet                            #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL6:ORDer                             #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL6:STARt                             #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SIGNAL:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS2:SENT:SIGNAL:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS2:SENT:SIGNAL:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS2:SENT:SIGNAL:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS2:SENT:SIGNAL:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS2:SENT:SIGNAL:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS2:SENT:SOURce                                    #0644  SET 41319C68  GET 41319CA8  P0_42B1B288
SBUS2:SENT:TOLerance                                 #0652  SET 4131A004  GET 4131A044  P0_42B1EC44
SBUS2:SENT:TRIGger                                   #0659  SET 4131A148  GET 4131A188  P0_42B1BFA4
SBUS2:SENT:TRIGger:FAST:DATA                         #0664  SET 4131A384  GET 4131A394  P1_String
SBUS2:SENT:TRIGger:SLOW:DATA                         #0663  SET 4131A338  GET 4131A378  P0_42B1EC44
SBUS2:SENT:TRIGger:SLOW:ID                           #0661  SET 4131A240  GET 4131A280  P0_42B1EC44
SBUS2:SENT:TRIGger:SLOW:ILENgth                      #0662  SET 4131A2BC  GET 4131A2FC  P0_42B1BF54
SBUS2:SENT:TRIGger:TOLerance                         #0660  SET 4131A1C4  GET 4131A204  P0_42B1EC44
SBUS2:SETup                                          #0480                GET 41316510
SBUS2:SPI:BITorder                                   #0552  SET 41317BFC  GET 41317C3C  P0_42B1C684
SBUS2:SPI:CLOCk:SLOPe                                #0557  SET 41317E68  GET 41317EA8  P0_42B1B2F0
SBUS2:SPI:CLOCk:TIMeout                              #0558  SET 41317EE4  GET 41317F24  P1_Float64
SBUS2:SPI:DELay                                      #0564  SET 413180E4  GET 4131810C  P0_42B1C63C
SBUS2:SPI:FRAMing                                    #0550  SET 41317B04  GET 41317B44  P0_42B1C764
SBUS2:SPI:SOURce:CLOCk                               #0553  SET 41317C78  GET 41317CB8  P0_42B1B288
SBUS2:SPI:SOURce:DATA                                #0554  SET 41317CF4  GET 41317D34  P0_42B1B288
SBUS2:SPI:SOURce:FRAMe                               #0556  SET 41317DEC  GET 41317E2C  P0_42B1B288
SBUS2:SPI:SOURce:MISO                                #0555  SET 41317D70  GET 41317DB0  P0_42B1B288
SBUS2:SPI:SOURce:MOSI                                #0554  SET 41317CF4  GET 41317D34  P0_42B1B288
SBUS2:SPI:TRIGger:PATTern:MISO:DATA                  #0561  SET 41317FCC  GET 41317FDC  P1_String
SBUS2:SPI:TRIGger:PATTern:MISO:WIDTh                 #0562  SET 4131801C  GET 4131805C  P1_Int32
SBUS2:SPI:TRIGger:PATTern:MOSI:DATA                  #0559  SET 41317F30  GET 41317F40  P1_String
SBUS2:SPI:TRIGger:PATTern:MOSI:WIDTh                 #0560  SET 41317F80  GET 41317FC0  P1_Int32
SBUS2:SPI:TRIGger:TYPE                               #0563  SET 41318098  GET 413180D8  P0_42B1C740
SBUS2:SPI:TRUNcate                                   #0565  SET 4131811C  GET 41318144  P0_42B1C63C
SBUS2:SPI:WIDTh                                      #0551  SET 41317B80  GET 41317BC0  P1_Int32
SBUS2:UART:BASe                                      #0566  SET 41318184  GET 413181C4  P0_42B1C734
SBUS2:UART:BAUDrate                                  #0576  SET 41318438  GET 41318480  P1_Int32
SBUS2:UART:BITorder                                  #0578  SET 41318538  GET 41318578  P0_42B1C684
SBUS2:UART:COUNt:ERRor                               #0569                GET 41318218
SBUS2:UART:COUNt:RESet                               #0568  SET 41318208
SBUS2:UART:COUNt:RXFRames                            #0571                GET 41318238
SBUS2:UART:COUNt:TXFRames                            #0570                GET 41318228
SBUS2:UART:FRAMing                                   #0567  SET 413181D0  GET 413181F8  P0_42B1C4FC
SBUS2:UART:PARity                                    #0575  SET 413183EC  GET 4131842C  P0_42B1C4F0
SBUS2:UART:POLarity                                  #0577  SET 413184BC  GET 413184FC  P0_42B1C4D0
SBUS2:UART:SOURce:RX                                 #0573  SET 413182F4  GET 41318334  P0_42B1C634
SBUS2:UART:SOURce:TX                                 #0572  SET 41318278  GET 413182B8  P0_42B1C634
SBUS2:UART:TRIGger:BASe                              #0581  SET 413186AC  GET 413186EC  P0_42B1B4F4
SBUS2:UART:TRIGger:BURSt                             #0584  SET 413187E0  GET 41318808  P0_42B1C444
SBUS2:UART:TRIGger:DATA                              #0582  SET 413186F8  GET 41318758  P1_Int32
SBUS2:UART:TRIGger:IDLe                              #0583  SET 41318794  GET 413187D4  P1_Float64
SBUS2:UART:TRIGger:QUALifier                         #0580  SET 41318630  GET 41318670  P0_42B1C468
SBUS2:UART:TRIGger:TYPE                              #0579  SET 413185B4  GET 413185F4  P0_42B1C4C4
SBUS2:UART:WIDTh                                     #0574  SET 41318370  GET 413183B0  P0_42B1EC44
SBUS2:USB:AUTosetup                                  #0624  SET 413196F0
SBUS2:USB:BASE                                       #0623  SET 41319674  GET 413196B4  P0_42B1C230
SBUS2:USB:SOURce:DIFFerential                        #0627  SET 41319820  GET 41319860  P0_42B1AB64
SBUS2:USB:SOURce:DMINus                              #0625  SET 41319728  GET 41319768  P0_42B1C220
SBUS2:USB:SOURce:DPLus                               #0626  SET 413197A4  GET 413197E4  P0_42B1C220
SBUS2:USB:SPEed                                      #0621  SET 4131957C  GET 413195BC  P0_42B1C2BC
SBUS2:USB:TRIGger                                    #0622  SET 413195F8  GET 41319638  P0_42B1C29C
SBUS2:USB:TRIGger:ADDRess                            #0635  SET 41319B18  GET 41319B28  P1_String
SBUS2:USB:TRIGger:CRC                                #0637  SET 41319B58  GET 41319B68  P1_String
SBUS2:USB:TRIGger:DATA                               #0632  SET 41319A5C  GET 41319A6C  P1_String
SBUS2:USB:TRIGger:DATA:LENGth                        #0633  SET 41319AAC  GET 41319AEC  P0_42B1EC44
SBUS2:USB:TRIGger:ENDPoint                           #0636  SET 41319B38  GET 41319B48  P1_String
SBUS2:USB:TRIGger:ET                                 #0643  SET 41319C18  GET 41319C28  P1_String
SBUS2:USB:TRIGger:FRAMe                              #0638  SET 41319B78  GET 41319B88  P1_String
SBUS2:USB:TRIGger:HADDress                           #0639  SET 41319B98  GET 41319BA8  P1_String
SBUS2:USB:TRIGger:PCHeck                             #0634  SET 41319AF8  GET 41319B08  P1_String
SBUS2:USB:TRIGger:PID:DATA                           #0629  SET 41319918  GET 41319958  P0_42B1C0BC
SBUS2:USB:TRIGger:PID:HANDshake                      #0630  SET 41319994  GET 413199D4  P0_42B1C098
SBUS2:USB:TRIGger:PID:SPECial                        #0631  SET 41319A10  GET 41319A50  P0_42B1C074
SBUS2:USB:TRIGger:PID:TOKen                          #0628  SET 4131989C  GET 413198DC  P0_42B1C0E0
SBUS2:USB:TRIGger:PORT                               #0641  SET 41319BD8  GET 41319BE8  P1_String
SBUS2:USB:TRIGger:SC                                 #0640  SET 41319BB8  GET 41319BC8  P1_String
SBUS2:USB:TRIGger:SEU                                #0642  SET 41319BF8  GET 41319C08  P1_String
SBUS2:USBPd:SOURce                                   #0713  SET 4131B8EC  GET 4131B92C  P0_42B1B288
SBUS2:USBPd:TRIGger                                  #0714  SET 4131B968  GET 4131B9A8  P0_42B1BE44
SBUS2:USBPd:TRIGger:HEADer                           #0715  SET 4131B9E4  GET 4131BA24  P0_42B1BDF0
SBUS2:USBPd:TRIGger:HEADer:CMESsage                  #0716  SET 4131BA60  GET 4131BAA0  P0_42B1BDCC
SBUS2:USBPd:TRIGger:HEADer:DMESsage                  #0717  SET 4131BADC  GET 4131BB1C  P0_42B1BD54
SBUS2:USBPd:TRIGger:HEADer:EMESsage                  #0718  SET 4131BB58  GET 4131BB98  P0_42B1BD18
SBUS2:USBPd:TRIGger:HEADer:QUALifier                 #0719  SET 4131BBD4  GET 4131BC14  P0_42B1BCB8
SBUS2:USBPd:TRIGger:HEADer:VALue                     #0720  SET 4131BC20  GET 4131BC30  P1_String
SBUS2:VIEW                                           #0481  SET 41316524  GET 41316534  P1_BoolNrf
SBUS:A429:AUTosetup                                  #0606  SET 4131910C
SBUS:A429:BASe                                       #0605  SET 41319090  GET 413190D0  P0_42B1C734
SBUS:A429:BAUDrate                                   #0610  SET 41319288  GET 413192D0  P1_Int32
SBUS:A429:COUNt:ERRor                                #0619                GET 4131952C
SBUS:A429:COUNt:RESet                                #0618  SET 4131951C
SBUS:A429:COUNt:WORD                                 #0620                GET 4131953C
SBUS:A429:FORMat                                     #0608  SET 413191C0  GET 41319200  P0_42B1C31C
SBUS:A429:SIGNal                                     #0611  SET 4131930C  GET 4131934C  P0_42B1C2DC
SBUS:A429:SOURce                                     #0607  SET 41319144  GET 41319184  P0_42B1B288
SBUS:A429:SPEed                                      #0609  SET 4131923C  GET 4131927C  P0_42B1C2FC
SBUS:A429:TRIGger:LABel                              #0613  SET 413193D4  GET 41319434  P1_Int32
SBUS:A429:TRIGger:PATTern:DATA                       #0615  SET 413194BC  GET 413194CC  P1_String
SBUS:A429:TRIGger:PATTern:SDI                        #0616  SET 413194DC  GET 413194EC  P1_String
SBUS:A429:TRIGger:PATTern:SSM                        #0617  SET 413194FC  GET 4131950C  P1_String
SBUS:A429:TRIGger:RANGe                              #0614  SET 41319440  GET 413194A4  P1_Int32
SBUS:A429:TRIGger:TYPE                               #0612  SET 41319388  GET 413193C8  P0_42B1C378
SBUS:CAN:COUNt:ERRor                                 #0503                GET 41316CE4
SBUS:CAN:COUNt:OVERload                              #0504                GET 41316CF4
SBUS:CAN:COUNt:RESet                                 #0502  SET 41316CDC
SBUS:CAN:COUNt:SPEC                                  #0507                GET 41316D24
SBUS:CAN:COUNt:TOTal                                 #0505                GET 41316D04
SBUS:CAN:COUNt:UTILization                           #0506                GET 41316D14
SBUS:CAN:DISPlay                                     #0485  SET 413166E8  GET 41316728  P0_42B1C970
SBUS:CAN:FDSPoint                                    #0493  SET 41316A10  GET 41316A50  P0_42B1EC44
SBUS:CAN:FDSTandard                                  #0494  SET 41316A8C  GET 41316ACC  P0_42B1C66C
SBUS:CAN:SAMPlepoint                                 #0492  SET 41316994  GET 413169D4  P0_42B1EC44
SBUS:CAN:SIGNal:BAUDrate                             #0498  SET 41316B3C  GET 41316B84  P1_Int32
SBUS:CAN:SIGNal:DEFinition                           #0500  SET 41316C14  GET 41316C54  P0_42B1CA38
SBUS:CAN:SIGNal:FDBaudrate                           #0499  SET 41316B90  GET 41316BD8  P1_Int32
SBUS:CAN:SOURce                                      #0501  SET 41316C90  GET 41316CD0  P0_42B1B288
SBUS:CAN:TRIGger                                     #0483  SET 413165F0  GET 41316630  P0_42B1CA00
SBUS:CAN:TRIGger:IDFilter                            #0484  SET 4131666C  GET 413166AC  P1_BoolNrf
SBUS:CAN:TRIGger:PATTern:DATA                        #0486  SET 41316734  GET 41316744  P1_String
SBUS:CAN:TRIGger:PATTern:DATA:DLC                    #0489  SET 4131687C  GET 413168BC  P0_42B1EC44
SBUS:CAN:TRIGger:PATTern:DATA:LENGth                 #0487  SET 41316784  GET 413167C4  P0_42B1EC44
SBUS:CAN:TRIGger:PATTern:DATA:STARt                  #0488  SET 41316800  GET 41316840  P0_42B1EC44
SBUS:CAN:TRIGger:PATTern:ID                          #0490  SET 413168C8  GET 413168D8  P1_String
SBUS:CAN:TRIGger:PATTern:ID:MODE                     #0491  SET 41316918  GET 41316958  P0_42B1BC44
SBUS:CAN:TRIGger:SYMBolic:MESSage                    #0495  SET 41316AD8  GET 41316AE8  P1_String
SBUS:CAN:TRIGger:SYMBolic:SIGNal                     #0496  SET 41316AF8  GET 41316B08  P1_String
SBUS:CAN:TRIGger:SYMBolic:VALue                      #0497  SET 41316B18  GET 41316B2C  P0_42B1EC44
SBUS:CXPI:BAUDrate                                   #0667  SET 4131A4CC  GET 4131A50C  P0_42B1EC44
SBUS:CXPI:PARity                                     #0668  SET 4131A548  GET 4131A588  P1_BoolNrf
SBUS:CXPI:SOURce                                     #0665  SET 4131A3D4  GET 4131A414  P0_42B1B288
SBUS:CXPI:TOLerance                                  #0666  SET 4131A450  GET 4131A490  P0_42B1EC44
SBUS:CXPI:TRIGger                                    #0669  SET 4131A5C4  GET 4131A604  P0_42B1BF3C
SBUS:CXPI:TRIGger:IDFilter                           #0670  SET 4131A640  GET 4131A680  P1_BoolNrf
SBUS:CXPI:TRIGger:PATTern:DATA                       #0672  SET 4131A708  GET 4131A718  P1_String
SBUS:CXPI:TRIGger:PATTern:DATA:LENGth                #0673  SET 4131A758  GET 4131A798  P0_42B1EC44
SBUS:CXPI:TRIGger:PATTern:DATA:STARt                 #0674  SET 4131A7D4  GET 4131A814  P0_42B1EC44
SBUS:CXPI:TRIGger:PATTern:ID                         #0675  SET 4131A820  GET 4131A830  P1_String
SBUS:CXPI:TRIGger:PATTern:INFO:CT                    #0678  SET 4131A8DC  GET 4131A8EC  P1_String
SBUS:CXPI:TRIGger:PATTern:INFO:DLC                   #0676  SET 4131A870  GET 4131A8B0  P0_42B1EC44
SBUS:CXPI:TRIGger:PATTern:INFO:NM                    #0677  SET 4131A8BC  GET 4131A8CC  P1_String
SBUS:CXPI:TRIGger:PTYPe                              #0671  SET 4131A6BC  GET 4131A6FC  P1_BoolNrf
SBUS:DISPlay                                         #0481  SET 41316524  GET 41316534  P1_BoolNrf
SBUS:FLEXray:AUTosetup                               #0512  SET 41316EF8
SBUS:FLEXray:BAUDrate                                #0510  SET 41316E2C  GET 41316E3C  P1_Int32
SBUS:FLEXray:CHANnel                                 #0511  SET 41316E7C  GET 41316EBC  P0_42B1C654
SBUS:FLEXray:COUNt:ERRor                             #0514                GET 41316F10
SBUS:FLEXray:COUNt:NULL                              #0515                GET 41316F1C
SBUS:FLEXray:COUNt:RESet                             #0513  SET 41316F00
SBUS:FLEXray:COUNt:SYNC                              #0517                GET 41316F3C
SBUS:FLEXray:COUNt:TOTal                             #0516                GET 41316F2C
SBUS:FLEXray:SOURce                                  #0509  SET 41316DE0  GET 41316E20  P0_42B1A6C8
SBUS:FLEXray:TRIGger                                 #0508  SET 41316D64  GET 41316DA4  P0_42B1C964
SBUS:FLEXray:TRIGger:ERRor:TYPE                      #0525  SET 413171D0  GET 41317210  P0_42B1C8D4
SBUS:FLEXray:TRIGger:EVENt:AUToset                   #0518  SET 41316F7C
SBUS:FLEXray:TRIGger:EVENt:BSS:ID                    #0520  SET 41317000  GET 41317028  P0_42B1B9E8
SBUS:FLEXray:TRIGger:EVENt:TYPE                      #0519  SET 41316FB4  GET 41316FF4  P0_42B1C944
SBUS:FLEXray:TRIGger:FRAMe:CCBase                    #0521  SET 41317068  GET 413170A8  P0_42B1EC44
SBUS:FLEXray:TRIGger:FRAMe:CCRepetition              #0522  SET 413170B4  GET 413170DC  P0_42B1B9E8
SBUS:FLEXray:TRIGger:FRAMe:ID                        #0524  SET 41317168  GET 41317190  P0_42B1B9E8
SBUS:FLEXray:TRIGger:FRAMe:TYPE                      #0523  SET 4131711C  GET 4131715C  P0_42B1C918
SBUS:I2S:ALIGnment                                   #0588  SET 413189BC  GET 413189FC  P0_42B1C430
SBUS:I2S:BASe                                        #0585  SET 41318848  GET 41318888  P0_42B1C734
SBUS:I2S:CLOCk:SLOPe                                 #0596  SET 41318D9C  GET 41318DDC  P0_42B1B2F0
SBUS:I2S:RWIDth                                      #0587  SET 41318940  GET 41318980  P1_Int32
SBUS:I2S:SOURce:CLOCk                                #0593  SET 41318C28  GET 41318C68  P0_42B1B288
SBUS:I2S:SOURce:DATA                                 #0595  SET 41318D20  GET 41318D60  P0_42B1B288
SBUS:I2S:SOURce:WSELect                              #0594  SET 41318CA4  GET 41318CE4  P0_42B1B288
SBUS:I2S:TRIGger                                     #0591  SET 41318B30  GET 41318B70  P0_42B1C3F8
SBUS:I2S:TRIGger:AUDio                               #0590  SET 41318AB4  GET 41318AF4  P0_42B1BBAC
SBUS:I2S:TRIGger:PATTern:DATA                        #0598  SET 41318E08  GET 41318E18  P1_String
SBUS:I2S:TRIGger:PATTern:FORMat                      #0597  SET 41318DE8  GET 41318DF8  P0_42B1BA70
SBUS:I2S:TRIGger:RANGe                               #0592  SET 41318B7C  GET 41318BE0  P1_Int32
SBUS:I2S:TWIDth                                      #0586  SET 413188C4  GET 41318904  P1_Int32
SBUS:I2S:WSLow                                       #0589  SET 41318A38  GET 41318A78  P0_42B1C410
SBUS:IIC:ASIZe                                       #0526  SET 4131724C  GET 4131728C  P0_42B1C69C
SBUS:IIC:SOURce:CLOCk                                #0530  SET 4131740C  GET 4131744C  P0_42B1B288
SBUS:IIC:SOURce:DATA                                 #0531  SET 41317488  GET 413174C8  P0_42B1B288
SBUS:IIC:TRIGger:PATTern:ADDRess                     #0527  SET 41317298  GET 413172F8  P1_Int32
SBUS:IIC:TRIGger:PATTern:DAT2                        #0529  SET 41317370  GET 413173D0  P1_Int32
SBUS:IIC:TRIGger:PATTern:DATA                        #0528  SET 41317304  GET 41317364  P1_Int32
SBUS:IIC:TRIGger:PATTern:DATA2                       #0529  SET 41317370  GET 413173D0  P1_Int32
SBUS:IIC:TRIGger:QUALifier                           #0532  SET 41317504  GET 41317544  P0_42B1BBD0
SBUS:IIC:TRIGger:TYPE                                #0533  SET 41317580  GET 413175C0  P0_42B1C8B4
SBUS:LIN:DISPlay                                     #0536  SET 413176F4  GET 41317734  P0_42B1C77C
SBUS:LIN:PARity                                      #0534  SET 413175FC  GET 4131763C  P1_BoolNrf
SBUS:LIN:SAMP                                        #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS:LIN:SAMPLELOCATION                              #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS:LIN:SAMPLEPOINT                                 #0538  SET 413177AC  GET 413177BC  P1_Float32
SBUS:LIN:SIGNal:BAUDrate                             #0545  SET 41317948  GET 41317990  P1_Int32
SBUS:LIN:SIGNal:DEFinition                           #0549  SET 41317A88  GET 41317AC8  P0_42B1C7F4
SBUS:LIN:SOURce                                      #0539  SET 413177FC  GET 4131783C  P0_42B1B288
SBUS:LIN:STANdard                                    #0540  SET 41317878  GET 413178B8  P0_42B1C79C
SBUS:LIN:SYNCbreak                                   #0541  SET 413178C4  GET 413178D4  P1_Int16
SBUS:LIN:TRIGger                                     #0535  SET 41317678  GET 413176B8  P0_42B1C7D4
SBUS:LIN:TRIGger:ID                                  #0537  SET 41317740  GET 413177A0  P1_Int32
SBUS:LIN:TRIGger:PATTern:DATA                        #0547  SET 413179BC  GET 413179CC  P1_String
SBUS:LIN:TRIGger:PATTern:DATA:LENGth                 #0548  SET 41317A0C  GET 41317A4C  P0_42B1EC44
SBUS:LIN:TRIGger:PATTern:FORMat                      #0546  SET 4131799C  GET 413179AC  P0_42B1BA70
SBUS:LIN:TRIGger:SYMBolic:FRAMe                      #0542  SET 413178E4  GET 413178F4  P1_String
SBUS:LIN:TRIGger:SYMBolic:SIGNal                     #0543  SET 41317904  GET 41317914  P1_String
SBUS:LIN:TRIGger:SYMBolic:VALue                      #0544  SET 41317924  GET 41317938  P0_42B1EC44
SBUS:M1553:AUTosetup                                 #0600  SET 41318ED4
SBUS:M1553:BASe                                      #0599  SET 41318E58  GET 41318E98  P0_42B1C734
SBUS:M1553:SOURce                                    #0601  SET 41318F0C  GET 41318F4C  P0_42B1B288
SBUS:M1553:TRIGger:PATTern:DATA                      #0604  SET 41319040  GET 41319050  P1_String
SBUS:M1553:TRIGger:RTA                               #0602  SET 41318F58  GET 41318FB8  P1_Int32
SBUS:M1553:TRIGger:TYPE                              #0603  SET 41318FF4  GET 41319034  P0_42B1C3BC
SBUS:MANChester:BASE                                 #0691  SET 4131AEFC  GET 4131AF3C  P0_42B1C734
SBUS:MANChester:BAUDrate                             #0680  SET 4131A9A8  GET 4131A9E8  P0_42B1EC44
SBUS:MANChester:BITorder                             #0690  SET 4131AE80  GET 4131AEC0  P0_42B1C684
SBUS:MANChester:DISPlay                              #0682  SET 4131AAA0  GET 4131AAE0  P0_42B1BED0
SBUS:MANChester:DSIZe                                #0687  SET 4131AD0C  GET 4131AD4C  P0_42B1EC44
SBUS:MANChester:HSIZe                                #0685  SET 4131AC14  GET 4131AC54  P0_42B1EC44
SBUS:MANChester:IDLE:BITS                            #0692  SET 4131AF78  GET 4131AFB8  P0_42B1EC44
SBUS:MANChester:LOGic                                #0689  SET 4131AE04  GET 4131AE44  P0_42B1BEB8
SBUS:MANChester:SOURce                               #0679  SET 4131A92C  GET 4131A96C  P0_42B1B288
SBUS:MANChester:SSIZe                                #0684  SET 4131AB98  GET 4131ABD8  P0_42B1EC44
SBUS:MANChester:STARt                                #0683  SET 4131AB1C  GET 4131AB5C  P0_42B1EC44
SBUS:MANChester:TOLerance                            #0681  SET 4131AA24  GET 4131AA64  P0_42B1EC44
SBUS:MANChester:TRIGger                              #0693  SET 4131AFF4  GET 4131B034  P0_42B1BEA0
SBUS:MANChester:TRIGger:PATTern:VALue:DATA           #0694  SET 4131B040  GET 4131B050  P1_String
SBUS:MANChester:TRIGger:PATTern:VALue:WIDTh          #0695  SET 4131B090  GET 4131B0D0  P1_Int32
SBUS:MANChester:TSIZe                                #0688  SET 4131AD88  GET 4131ADC8  P0_42B1EC44
SBUS:MANChester:WSIZe                                #0686  SET 4131AC90  GET 4131ACD0  P0_42B1EC44
SBUS:MODE                                            #0482  SET 41316574  GET 413165B4  P0_42B1C710
SBUS:NRZ:BASE                                        #0707  SET 4131B660  GET 4131B6A0  P0_42B1C734
SBUS:NRZ:BAUDrate                                    #0697  SET 4131B188  GET 4131B1C8  P0_42B1EC44
SBUS:NRZ:BITorder                                    #0706  SET 4131B5E4  GET 4131B624  P0_42B1C684
SBUS:NRZ:DISPlay                                     #0698  SET 4131B204  GET 4131B244  P0_42B1BED0
SBUS:NRZ:DSIZe                                       #0702  SET 4131B3F4  GET 4131B434  P0_42B1EC44
SBUS:NRZ:FSIZe                                       #0704  SET 4131B4EC  GET 4131B52C  P0_42B1EC44
SBUS:NRZ:HSIZe                                       #0700  SET 4131B2FC  GET 4131B33C  P0_42B1EC44
SBUS:NRZ:IDLE:BITS                                   #0709  SET 4131B758  GET 4131B798  P0_42B1EC44
SBUS:NRZ:IDLE:STATe                                  #0708  SET 4131B6DC  GET 4131B71C  P0_42B1BE74
SBUS:NRZ:LOGic                                       #0705  SET 4131B568  GET 4131B5A8  P0_42B1BE80
SBUS:NRZ:SOURce                                      #0696  SET 4131B10C  GET 4131B14C  P0_42B1B288
SBUS:NRZ:STARt                                       #0699  SET 4131B280  GET 4131B2C0  P0_42B1EC44
SBUS:NRZ:TRIGger                                     #0710  SET 4131B7D4  GET 4131B814  P0_42B1BE5C
SBUS:NRZ:TRIGger:PATTern:VALue:DATA                  #0711  SET 4131B820  GET 4131B830  P1_String
SBUS:NRZ:TRIGger:PATTern:VALue:WIDTh                 #0712  SET 4131B870  GET 4131B8B0  P1_Int32
SBUS:NRZ:TSIZe                                       #0703  SET 4131B470  GET 4131B4B0  P0_42B1EC44
SBUS:NRZ:WSIZe                                       #0701  SET 4131B378  GET 4131B3B8  P0_42B1EC44
SBUS:SENT:CLOCk                                      #0645  SET 41319CE4  GET 41319D24  P1_Float64
SBUS:SENT:CRC                                        #0650  SET 41319F0C  GET 41319F4C  P0_42B1C004
SBUS:SENT:DISPlay                                    #0649  SET 41319E90  GET 41319ED0  P0_42B1C024
SBUS:SENT:FORMat                                     #0651  SET 41319F88  GET 41319FC8  P0_42B1BFEC
SBUS:SENT:IDLE                                       #0646  SET 41319D60  GET 41319DA0  P0_42B1C050
SBUS:SENT:LENGth                                     #0647  SET 41319DDC  GET 41319E1C  P0_42B1EC44
SBUS:SENT:PPULse                                     #0648  SET 41319E28  GET 41319E50  P0_42B1C044
SBUS:SENT:SIGN1:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN1:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN1:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN1:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN1:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN1:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGN2:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN2:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN2:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN2:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN2:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN2:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGN3:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN3:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN3:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN3:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN3:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN3:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGN4:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN4:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN4:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN4:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN4:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN4:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGN5:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN5:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN5:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN5:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN5:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN5:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGN6:DISPlay                              #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN6:LENGth                               #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN6:MULTiplier                           #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN6:OFFSet                               #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN6:ORDer                                #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN6:STARt                                #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGN:DISPlay                               #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGN:LENGth                                #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGN:MULTiplier                            #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGN:OFFSet                                #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGN:ORDer                                 #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGN:STARt                                 #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL1:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL1:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL1:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL1:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL1:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL1:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL2:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL2:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL2:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL2:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL2:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL2:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL3:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL3:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL3:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL3:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL3:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL3:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL4:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL4:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL4:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL4:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL4:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL4:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL5:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL5:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL5:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL5:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL5:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL5:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL6:DISPlay                            #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL6:LENGth                             #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL6:MULTiplier                         #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL6:OFFSet                             #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL6:ORDer                              #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL6:STARt                              #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SIGNAL:DISPlay                             #0653  SET 4131A050  GET 4131A060  P1_BoolNrf
SBUS:SENT:SIGNAL:LENGth                              #0654  SET 4131A070  GET 4131A080  P0_42B1EC44
SBUS:SENT:SIGNAL:MULTiplier                          #0656  SET 4131A0B0  GET 4131A0C4  P0_42B1EC44
SBUS:SENT:SIGNAL:OFFSet                              #0657  SET 4131A0D4  GET 4131A0E8  P0_42B1EC44
SBUS:SENT:SIGNAL:ORDer                               #0658  SET 4131A0F8  GET 4131A108  P0_42B1BFBC
SBUS:SENT:SIGNAL:STARt                               #0655  SET 4131A090  GET 4131A0A0  P0_42B1EC44
SBUS:SENT:SOURce                                     #0644  SET 41319C68  GET 41319CA8  P0_42B1B288
SBUS:SENT:TOLerance                                  #0652  SET 4131A004  GET 4131A044  P0_42B1EC44
SBUS:SENT:TRIGger                                    #0659  SET 4131A148  GET 4131A188  P0_42B1BFA4
SBUS:SENT:TRIGger:FAST:DATA                          #0664  SET 4131A384  GET 4131A394  P1_String
SBUS:SENT:TRIGger:SLOW:DATA                          #0663  SET 4131A338  GET 4131A378  P0_42B1EC44
SBUS:SENT:TRIGger:SLOW:ID                            #0661  SET 4131A240  GET 4131A280  P0_42B1EC44
SBUS:SENT:TRIGger:SLOW:ILENgth                       #0662  SET 4131A2BC  GET 4131A2FC  P0_42B1BF54
SBUS:SENT:TRIGger:TOLerance                          #0660  SET 4131A1C4  GET 4131A204  P0_42B1EC44
SBUS:SETup                                           #0480                GET 41316510
SBUS:SPI:BITorder                                    #0552  SET 41317BFC  GET 41317C3C  P0_42B1C684
SBUS:SPI:CLOCk:SLOPe                                 #0557  SET 41317E68  GET 41317EA8  P0_42B1B2F0
SBUS:SPI:CLOCk:TIMeout                               #0558  SET 41317EE4  GET 41317F24  P1_Float64
SBUS:SPI:DELay                                       #0564  SET 413180E4  GET 4131810C  P0_42B1C63C
SBUS:SPI:FRAMing                                     #0550  SET 41317B04  GET 41317B44  P0_42B1C764
SBUS:SPI:SOURce:CLOCk                                #0553  SET 41317C78  GET 41317CB8  P0_42B1B288
SBUS:SPI:SOURce:DATA                                 #0554  SET 41317CF4  GET 41317D34  P0_42B1B288
SBUS:SPI:SOURce:FRAMe                                #0556  SET 41317DEC  GET 41317E2C  P0_42B1B288
SBUS:SPI:SOURce:MISO                                 #0555  SET 41317D70  GET 41317DB0  P0_42B1B288
SBUS:SPI:SOURce:MOSI                                 #0554  SET 41317CF4  GET 41317D34  P0_42B1B288
SBUS:SPI:TRIGger:PATTern:MISO:DATA                   #0561  SET 41317FCC  GET 41317FDC  P1_String
SBUS:SPI:TRIGger:PATTern:MISO:WIDTh                  #0562  SET 4131801C  GET 4131805C  P1_Int32
SBUS:SPI:TRIGger:PATTern:MOSI:DATA                   #0559  SET 41317F30  GET 41317F40  P1_String
SBUS:SPI:TRIGger:PATTern:MOSI:WIDTh                  #0560  SET 41317F80  GET 41317FC0  P1_Int32
SBUS:SPI:TRIGger:TYPE                                #0563  SET 41318098  GET 413180D8  P0_42B1C740
SBUS:SPI:TRUNcate                                    #0565  SET 4131811C  GET 41318144  P0_42B1C63C
SBUS:SPI:WIDTh                                       #0551  SET 41317B80  GET 41317BC0  P1_Int32
SBUS:UART:BASe                                       #0566  SET 41318184  GET 413181C4  P0_42B1C734
SBUS:UART:BAUDrate                                   #0576  SET 41318438  GET 41318480  P1_Int32
SBUS:UART:BITorder                                   #0578  SET 41318538  GET 41318578  P0_42B1C684
SBUS:UART:COUNt:ERRor                                #0569                GET 41318218
SBUS:UART:COUNt:RESet                                #0568  SET 41318208
SBUS:UART:COUNt:RXFRames                             #0571                GET 41318238
SBUS:UART:COUNt:TXFRames                             #0570                GET 41318228
SBUS:UART:FRAMing                                    #0567  SET 413181D0  GET 413181F8  P0_42B1C4FC
SBUS:UART:PARity                                     #0575  SET 413183EC  GET 4131842C  P0_42B1C4F0
SBUS:UART:POLarity                                   #0577  SET 413184BC  GET 413184FC  P0_42B1C4D0
SBUS:UART:SOURce:RX                                  #0573  SET 413182F4  GET 41318334  P0_42B1C634
SBUS:UART:SOURce:TX                                  #0572  SET 41318278  GET 413182B8  P0_42B1C634
SBUS:UART:TRIGger:BASe                               #0581  SET 413186AC  GET 413186EC  P0_42B1B4F4
SBUS:UART:TRIGger:BURSt                              #0584  SET 413187E0  GET 41318808  P0_42B1C444
SBUS:UART:TRIGger:DATA                               #0582  SET 413186F8  GET 41318758  P1_Int32
SBUS:UART:TRIGger:IDLe                               #0583  SET 41318794  GET 413187D4  P1_Float64
SBUS:UART:TRIGger:QUALifier                          #0580  SET 41318630  GET 41318670  P0_42B1C468
SBUS:UART:TRIGger:TYPE                               #0579  SET 413185B4  GET 413185F4  P0_42B1C4C4
SBUS:UART:WIDTh                                      #0574  SET 41318370  GET 413183B0  P0_42B1EC44
SBUS:USB:AUTosetup                                   #0624  SET 413196F0
SBUS:USB:BASE                                        #0623  SET 41319674  GET 413196B4  P0_42B1C230
SBUS:USB:SOURce:DIFFerential                         #0627  SET 41319820  GET 41319860  P0_42B1AB64
SBUS:USB:SOURce:DMINus                               #0625  SET 41319728  GET 41319768  P0_42B1C220
SBUS:USB:SOURce:DPLus                                #0626  SET 413197A4  GET 413197E4  P0_42B1C220
SBUS:USB:SPEed                                       #0621  SET 4131957C  GET 413195BC  P0_42B1C2BC
SBUS:USB:TRIGger                                     #0622  SET 413195F8  GET 41319638  P0_42B1C29C
SBUS:USB:TRIGger:ADDRess                             #0635  SET 41319B18  GET 41319B28  P1_String
SBUS:USB:TRIGger:CRC                                 #0637  SET 41319B58  GET 41319B68  P1_String
SBUS:USB:TRIGger:DATA                                #0632  SET 41319A5C  GET 41319A6C  P1_String
SBUS:USB:TRIGger:DATA:LENGth                         #0633  SET 41319AAC  GET 41319AEC  P0_42B1EC44
SBUS:USB:TRIGger:ENDPoint                            #0636  SET 41319B38  GET 41319B48  P1_String
SBUS:USB:TRIGger:ET                                  #0643  SET 41319C18  GET 41319C28  P1_String
SBUS:USB:TRIGger:FRAMe                               #0638  SET 41319B78  GET 41319B88  P1_String
SBUS:USB:TRIGger:HADDress                            #0639  SET 41319B98  GET 41319BA8  P1_String
SBUS:USB:TRIGger:PCHeck                              #0634  SET 41319AF8  GET 41319B08  P1_String
SBUS:USB:TRIGger:PID:DATA                            #0629  SET 41319918  GET 41319958  P0_42B1C0BC
SBUS:USB:TRIGger:PID:HANDshake                       #0630  SET 41319994  GET 413199D4  P0_42B1C098
SBUS:USB:TRIGger:PID:SPECial                         #0631  SET 41319A10  GET 41319A50  P0_42B1C074
SBUS:USB:TRIGger:PID:TOKen                           #0628  SET 4131989C  GET 413198DC  P0_42B1C0E0
SBUS:USB:TRIGger:PORT                                #0641  SET 41319BD8  GET 41319BE8  P1_String
SBUS:USB:TRIGger:SC                                  #0640  SET 41319BB8  GET 41319BC8  P1_String
SBUS:USB:TRIGger:SEU                                 #0642  SET 41319BF8  GET 41319C08  P1_String
SBUS:USBPd:SOURce                                    #0713  SET 4131B8EC  GET 4131B92C  P0_42B1B288
SBUS:USBPd:TRIGger                                   #0714  SET 4131B968  GET 4131B9A8  P0_42B1BE44
SBUS:USBPd:TRIGger:HEADer                            #0715  SET 4131B9E4  GET 4131BA24  P0_42B1BDF0
SBUS:USBPd:TRIGger:HEADer:CMESsage                   #0716  SET 4131BA60  GET 4131BAA0  P0_42B1BDCC
SBUS:USBPd:TRIGger:HEADer:DMESsage                   #0717  SET 4131BADC  GET 4131BB1C  P0_42B1BD54
SBUS:USBPd:TRIGger:HEADer:EMESsage                   #0718  SET 4131BB58  GET 4131BB98  P0_42B1BD18
SBUS:USBPd:TRIGger:HEADer:QUALifier                  #0719  SET 4131BBD4  GET 4131BC14  P0_42B1BCB8
SBUS:USBPd:TRIGger:HEADer:VALue                      #0720  SET 4131BC20  GET 4131BC30  P1_String
SBUS:VIEW                                            #0481  SET 41316524  GET 41316534  P1_BoolNrf
SEARch:COUNt                                         #0724                GET 4131BCA0
SEARch:EDGE:SLOPe                                    #0790  SET 4131C930  GET 4131C940  P0_42B1B2E0
SEARch:EDGE:SOURce                                   #0791  SET 4131C954  GET 4131C964  P0_42B1B288
SEARch:EVENt                                         #0723  SET 4131BC88  GET 4131BC94  P0_42B1EC44
SEARch:GLITch:GREaterthan                            #0792  SET 4131C978  GET 4131C988  P1_Float64
SEARch:GLITch:LESSthan                               #0793  SET 4131C99C  GET 4131C9AC  P1_Float64
SEARch:GLITch:POLarity                               #0796  SET 4131CA14  GET 4131CA24  P0_42B1B2F0
SEARch:GLITch:QUALifier                              #0794  SET 4131C9C0  GET 4131C9D0  P0_42B1B718
SEARch:GLITch:RANGe                                  #0795  SET 4131C9E4  GET 4131CA00  P1_Float64
SEARch:GLITch:SOURce                                 #0797  SET 4131CA38  GET 4131CA48  P0_42B1B288
SEARch:MODE                                          #0722  SET 4131BC64  GET 4131BC74  P0_42B1BC94
SEARch:PEAK:EXCursion                                #0808  SET 4131CBC4  GET 4131CBD4  P1_Float64
SEARch:PEAK:NPEaks                                   #0807  SET 4131CBA0  GET 4131CBB0  P1_Int32
SEARch:PEAK:SOURce                                   #0809  SET 4131CBE8  GET 4131CBF4  P0_42B1B9D8
SEARch:PEAK:THReshold                                #0806  SET 4131CB7C  GET 4131CB8C  P1_Float64
SEARch:RUNT:POLarity                                 #0798  SET 4131CA5C  GET 4131CA6C  P0_42B1B2E0
SEARch:RUNT:QUALifier                                #0799  SET 4131CA80  GET 4131CA90  P0_42B1B718
SEARch:RUNT:SOURce                                   #0801  SET 4131CAC8  GET 4131CAD8  P0_42B1B288
SEARch:RUNT:TIME                                     #0800  SET 4131CAA4  GET 4131CAB4  P1_Float64
SEARch:SERial:A429:LABel                             #0766  SET 4131C318  GET 4131C378  P1_Int32
SEARch:SERial:A429:MODE                              #0765  SET 4131C2CC  GET 4131C30C  P0_42B1B960
SEARch:SERial:A429:PATTern:DATA                      #0767  SET 4131C384  GET 4131C390  P1_String
SEARch:SERial:A429:PATTern:SDI                       #0768  SET 4131C39C  GET 4131C3A8  P1_String
SEARch:SERial:A429:PATTern:SSM                       #0769  SET 4131C3B4  GET 4131C3C0  P1_String
SEARch:SERial:CAN:MODE                               #0729  SET 4131BD24  GET 4131BD34  P0_42B1BC2C
SEARch:SERial:CAN:PATTern:DATA                       #0725  SET 4131BCAC  GET 4131BCB8  P1_String
SEARch:SERial:CAN:PATTern:DATA:LENGth                #0726  SET 4131BCC4  GET 4131BCD4  P0_42B1EC44
SEARch:SERial:CAN:PATTern:ID                         #0727  SET 4131BCE8  GET 4131BCF4  P1_String
SEARch:SERial:CAN:PATTern:ID:MODE                    #0728  SET 4131BD00  GET 4131BD10  P0_42B1BC44
SEARch:SERial:CAN:SYMBolic:MESSage                   #0730  SET 4131BD48  GET 4131BD54  P1_String
SEARch:SERial:CAN:SYMBolic:SIGNal                    #0731  SET 4131BD60  GET 4131BD6C  P1_String
SEARch:SERial:CAN:SYMBolic:VALue                     #0732  SET 4131BD78  GET 4131BD88  P0_42B1EC44
SEARch:SERial:FLEXray:CYCLe                          #0762  SET 4131C22C  GET 4131C254  P0_42B1B9E8
SEARch:SERial:FLEXray:DATA                           #0763  SET 4131C260  GET 4131C26C  P1_String
SEARch:SERial:FLEXray:DATA:LENGth                    #0764  SET 4131C278  GET 4131C288  P0_42B1EC44
SEARch:SERial:FLEXray:FRAMe                          #0761  SET 4131C1F8  GET 4131C220  P0_42B1B9E8
SEARch:SERial:FLEXray:MODE                           #0760  SET 4131C1D4  GET 4131C1E4  P0_42B1BA18
SEARch:SERial:I2S:AUDio                              #0738  SET 4131BE90  GET 4131BEA0  P0_42B1BBAC
SEARch:SERial:I2S:MODE                               #0739  SET 4131BEB4  GET 4131BEC4  P0_42B1BAE8
SEARch:SERial:I2S:PATTern:DATA                       #0742  SET 4131BF60  GET 4131BF6C  P1_String
SEARch:SERial:I2S:PATTern:FORMat                     #0741  SET 4131BF48  GET 4131BF54  P0_42B1BA70
SEARch:SERial:I2S:RANGe                              #0740  SET 4131BED8  GET 4131BF34  P1_Int32
SEARch:SERial:IIC:MODE                               #0737  SET 4131BE6C  GET 4131BE7C  P0_42B1BB48
SEARch:SERial:IIC:PATTern:ADDRess                    #0733  SET 4131BD94  GET 4131BDBC  P1_Int32
SEARch:SERial:IIC:PATTern:DAT2                       #0735  SET 4131BE0C  GET 4131BE34  P1_Int32
SEARch:SERial:IIC:PATTern:DATA                       #0734  SET 4131BDD0  GET 4131BDF8  P1_Int32
SEARch:SERial:IIC:PATTern:DATA2                      #0735  SET 4131BE0C  GET 4131BE34  P1_Int32
SEARch:SERial:IIC:QUALifier                          #0736  SET 4131BE48  GET 4131BE58  P0_42B1BBD0
SEARch:SERial:LIN:ID                                 #0744  SET 4131BF9C  GET 4131BFC4  P1_Int32
SEARch:SERial:LIN:MODE                               #0743  SET 4131BF78  GET 4131BF88  P0_42B1BB8C
SEARch:SERial:LIN:PATTern:DATA                       #0746  SET 4131BFF0  GET 4131BFFC  P1_String
SEARch:SERial:LIN:PATTern:DATA:LENGth                #0747  SET 4131C008  GET 4131C018  P0_42B1EC44
SEARch:SERial:LIN:PATTern:FORMat                     #0745  SET 4131BFD8  GET 4131BFE4  P0_42B1BA70
SEARch:SERial:LIN:SYMBolic:FRAMe                     #0748  SET 4131C02C  GET 4131C038  P1_String
SEARch:SERial:LIN:SYMBolic:SIGNal                    #0749  SET 4131C044  GET 4131C050  P1_String
SEARch:SERial:LIN:SYMBolic:VALue                     #0750  SET 4131C05C  GET 4131C06C  P0_42B1EC44
SEARch:SERial:M1553:MODE                             #0757  SET 4131C15C  GET 4131C16C  P0_42B1BA50
SEARch:SERial:M1553:PATTern:DATA                     #0759  SET 4131C1BC  GET 4131C1C8  P1_String
SEARch:SERial:M1553:RTA                              #0758  SET 4131C180  GET 4131C1A8  P1_Int32
SEARch:SERial:SENT:FAST:DATA                         #0789  SET 4131C918  GET 4131C924  P1_String
SEARch:SERial:SENT:MODE                              #0786  SET 4131C7D4  GET 4131C814  P0_42B1B928
SEARch:SERial:SENT:SLOW:DATA                         #0788  SET 4131C8CC  GET 4131C90C  P0_42B1EC44
SEARch:SERial:SENT:SLOW:ID                           #0787  SET 4131C850  GET 4131C890  P0_42B1EC44
SEARch:SERial:SPI:MODE                               #0751  SET 4131C078  GET 4131C088  P0_42B1BB60
SEARch:SERial:SPI:PATTern:DATA                       #0752  SET 4131C09C  GET 4131C0A8  P1_String
SEARch:SERial:SPI:PATTern:WIDTh                      #0753  SET 4131C0B4  GET 4131C0C4  P1_Int32
SEARch:SERial:UART:DATA                              #0756  SET 4131C120  GET 4131C148  P1_Int32
SEARch:SERial:UART:MODE                              #0754  SET 4131C0D8  GET 4131C0E8  P0_42B1BAB8
SEARch:SERial:UART:QUALifier                         #0755  SET 4131C0FC  GET 4131C10C  P0_42B1BBD0
SEARch:SERial:USB:ADDRess                            #0773  SET 4131C4DC  GET 4131C4E8  P1_String
SEARch:SERial:USB:CRC                                #0775  SET 4131C50C  GET 4131C518  P1_String
SEARch:SERial:USB:DATA                               #0771  SET 4131C448  GET 4131C454  P1_String
SEARch:SERial:USB:DATA:LENGth                        #0772  SET 4131C490  GET 4131C4D0  P0_42B1EC44
SEARch:SERial:USB:ENDPoint                           #0774  SET 4131C4F4  GET 4131C500  P1_String
SEARch:SERial:USB:ET                                 #0781  SET 4131C59C  GET 4131C5A8  P1_String
SEARch:SERial:USB:FRAMe                              #0776  SET 4131C524  GET 4131C530  P1_String
SEARch:SERial:USB:HADDress                           #0777  SET 4131C53C  GET 4131C548  P1_String
SEARch:SERial:USB:MODE                               #0770  SET 4131C3FC  GET 4131C43C  P0_42B1C29C
SEARch:SERial:USB:PID:DATA                           #0783  SET 4131C660  GET 4131C6A0  P0_42B1C0BC
SEARch:SERial:USB:PID:HANDshake                      #0784  SET 4131C6DC  GET 4131C71C  P0_42B1C098
SEARch:SERial:USB:PID:SPECial                        #0785  SET 4131C758  GET 4131C798  P0_42B1C074
SEARch:SERial:USB:PID:TOKen                          #0782  SET 4131C5E4  GET 4131C624  P0_42B1C0E0
SEARch:SERial:USB:PORT                               #0779  SET 4131C56C  GET 4131C578  P1_String
SEARch:SERial:USB:SC                                 #0778  SET 4131C554  GET 4131C560  P1_String
SEARch:SERial:USB:SEU                                #0780  SET 4131C584  GET 4131C590  P1_String
SEARch:STATe                                         #0721  SET 4131BC40  GET 4131BC50  P1_BoolNrf
SEARch:TRANsition:QUALifier                          #0803  SET 4131CB10  GET 4131CB20  P0_42B1B718
SEARch:TRANsition:SLOPe                              #0802  SET 4131CAEC  GET 4131CAFC  P0_42B1B2F0
SEARch:TRANsition:SOURce                             #0805  SET 4131CB58  GET 4131CB68  P0_42B1B288
SEARch:TRANsition:TIME                               #0804  SET 4131CB34  GET 4131CB44  P1_Float64
SELect                                               #1142                GET 4131FD18
SELect:CH1:DISPlay                                   #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:CH2:DISPlay                                   #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:CH3:DISPlay                                   #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:CH4:DISPlay                                   #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:MATH1:DISPlay                                 #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:MATH:DISPlay                                  #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:REF1:DISPlay                                  #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:REF2:DISPlay                                  #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:REF3:DISPlay                                  #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SELect:REF4:DISPlay                                  #1143  SET 4131FD24  GET 4131FD34  P1_BoolNrf
SERial                                               #0433  SET 41315D84  GET 41315DAC  P0_42B1CF60
SINGle                                               #0429  SET 41315D34                             <2>
SRE                                                  #0010  SET 4130FE94  GET 4130FEA4  P1_Int32
STATus                                               #0434                GET 41315DD8
STB                                                  #0011                GET 4130FEB4
STOP                                                 #0429  SET 41315D34                             <1>
SYSTem:COMMunicate:GPIB:SELF:ADDRess                 #0813  SET 4131CC20  GET 4131CC30  P0_42B1EC44
SYSTem:DATA:VALue                                    #0842                GET 4131CFC4
SYSTem:DATA:VERify                                   #0841                GET 4131CFB0
SYSTem:DATE                                          #0816  SET 4131CC8C  GET 4131CCD8  P1_Int16
SYSTem:DEBug                                         #0817  SET 4131CCF4                P1_BoolNrf
SYSTem:DEBug:CLEar                                   #0824  SET 4131CE0C
SYSTem:DEBug:DATA                                    #0825                GET 4131CE1C
SYSTem:DEBug:DESTination                             #0818  SET 4131CD4C  GET 4131CD5C  P0_42B1B7DC
SYSTem:DEBug:DISPlay                                 #0823  SET 4131CDE8  GET 4131CDF8  P1_BoolNrf
SYSTem:DEBug:FNAMe                                   #0819  SET 4131CD70  GET 4131CD7C  P1_String
SYSTem:DEBug:STATe                                   #0821  SET 4131CDAC  GET 4131CDB8  P1_BoolNrf
SYSTem:DEBug:TRANsparent                             #0822  SET 4131CDC4  GET 4131CDD4  P1_BoolNrf
SYSTem:DEBug:WMODe                                   #0820  SET 4131CD88  GET 4131CD98  P0_42B1B7F4
SYSTem:DSP                                           #0826  SET 4131CE20                P1_String
SYSTem:ERRor                                         #0810                GET 4131CC00
SYSTem:ERRor                                         #0810                GET 4131CC00
SYSTem:GUI                                           #0833  SET 4131CEC0  GET 4131CECC  P1_BoolNrf
SYSTem:GUI:SHOW                                      #0834  SET 4131CED8  GET 4131CEE4  P1_BoolNrf
SYSTem:INTernal:ASSert                               #0889  SET 4131D48C
SYSTem:INTernal:CRASh                                #0890  SET 4131D490
SYSTem:INTernal:DIAGnostics                          #0896                GET 4131D4D4
SYSTem:INTernal:ECC4                                 #0895                GET 4131D4C8
SYSTem:INTernal:INSTall                              #0892  SET 4131D498  GET 4131D4A4  P1_String
SYSTem:INTernal:INSTall                              #1087  SET 4131D498                P1_String
SYSTem:INTernal:LAN:ADDRess:DNS                      #0902  SET 4131D550  GET 4131D55C  P1_String
SYSTem:INTernal:LAN:ADDRess:GATeway                  #0901  SET 4131D538  GET 4131D544  P1_String
SYSTem:INTernal:LAN:ADDRess:IP                       #0899  SET 4131D508  GET 4131D514  P1_String
SYSTem:INTernal:LAN:ADDRess:SUBNet                   #0900  SET 4131D520  GET 4131D52C  P1_String
SYSTem:INTernal:LAN:APPLy                            #0897  SET 4131D4E0
SYSTem:INTernal:LAN:AUTomatic                        #0898  SET 4131D4E4  GET 4131D4F4  P1_BoolNrf
SYSTem:INTernal:LAN:CONFiguration                    #0905                GET 4131D58C
SYSTem:INTernal:LAN:NAMe:DOMain                      #0904                GET 4131D580
SYSTem:INTernal:LAN:NAMe:HOST                        #0903  SET 4131D568  GET 4131D574  P1_String
SYSTem:INTernal:MTOTal                               #0894                GET 4131D4BC
SYSTem:INTernal:MUSage                               #0893                GET 4131D4B0
SYSTem:INTernal:REBoot                               #0891  SET 4131D494
SYSTem:LANGuage                                      #0829  SET 4131CE48  GET 4131CE54  P0_42B1A1B4
SYSTem:LANGuage                                      #0829  SET 4131CE48  GET 4131CE54  P0_42B1A1B4
SYSTem:LANGuage:DEFault                              #0830  SET 4131CE60  GET 4131CE70  P0_42B1A1B4
SYSTem:LANGuage:DEFault                              #0830  SET 4131CE60  GET 4131CE70  P0_42B1A1B4
SYSTem:LLED                                          #0831  SET 4131CE84  GET 4131CE94  P0_42B1B8A8
SYSTem:LOCK                                          #0832  SET 4131CEA8  GET 4131CEB4  P1_BoolNrf
SYSTem:MENU                                          #0847  SET 4131D030                P0_42B1B87C
SYSTem:PERSona:MANufacturer                          #0827  SET 4131CE2C  GET 4131CE38  P1_String
SYSTem:PERSona:MANufacturer:DEFault                  #0828  SET 4131CE44
SYSTem:PRECision                                     #0814  SET 4131CC44  GET 4131CC54  P1_BoolNrf
SYSTem:PRECision:LENGth                              #0815  SET 4131CC68  GET 4131CC78  P1_Int32
SYSTem:PRESet                                        #0812  SET 4131CC1C
SYSTem:PRODuction:CALibration:CHAN1:HYSTeresis       #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHAN1:PAGain           #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHAN1:PEAKing          #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHAN1:VERGain          #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHAN2:HYSTeresis       #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHAN2:PAGain           #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHAN2:PEAKing          #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHAN2:VERGain          #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHAN3:HYSTeresis       #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHAN3:PAGain           #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHAN3:PEAKing          #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHAN3:VERGain          #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHAN4:HYSTeresis       #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHAN4:PAGain           #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHAN4:PEAKing          #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHAN4:VERGain          #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHANNEL1:HYSTeresis    #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHANNEL1:PAGain        #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHANNEL1:PEAKing       #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHANNEL1:VERGain       #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHANNEL2:HYSTeresis    #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHANNEL2:PAGain        #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHANNEL2:PEAKing       #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHANNEL2:VERGain       #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHANNEL3:HYSTeresis    #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHANNEL3:PAGain        #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHANNEL3:PEAKing       #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHANNEL3:VERGain       #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:CHANNEL4:HYSTeresis    #0887                GET 4131D46C
SYSTem:PRODuction:CALibration:CHANNEL4:PAGain        #0885                GET 4131D43C
SYSTem:PRODuction:CALibration:CHANNEL4:PEAKing       #0886  SET 4131D44C  GET 4131D45C  P0_42B1EC44
SYSTem:PRODuction:CALibration:CHANNEL4:VERGain       #0888                GET 4131D47C
SYSTem:PRODuction:CALibration:LOG                    #0880                GET 4131D414
SYSTem:PRODuction:CALibration:MODe                   #0881  SET 4131D418  GET 4131D424  P0_42B1B814
SYSTem:PRODuction:CALibration:RECover                #0883  SET 4131D434
SYSTem:PRODuction:CALibration:RST                    #0879  SET 4131D410
SYSTem:PRODuction:CALibration:SAVe                   #0882  SET 4131D430
SYSTem:PRODuction:CALibration:STARt                  #0884  SET 4131D438
SYSTem:PRODuction:CDF                                #0859                GET 4131D154
SYSTem:PRODuction:DIALog:CLOSe                       #0868  SET 4131D23C                P0_42B1B890
SYSTem:PRODuction:DIALog:MAXimum                     #0869                GET 4131D25C
SYSTem:PRODuction:DIALog:OPEN                        #0867  SET 4131D21C                P0_42B1B890
SYSTem:PRODuction:DOWNload                           #0856                GET 4131D128
SYSTem:PRODuction:DOWNload:FILes                     #0857                GET 4131D134
SYSTem:PRODuction:KEY                                #0862  SET 4131D178                P0_42B1B890
SYSTem:PRODuction:KEY:HELD                           #0864  SET 4131D1A4                P0_42B1B890
SYSTem:PRODuction:KEY:MAXimum                        #0863                GET 4131D198
SYSTem:PRODuction:KEYBoard                           #0877  SET 4131D3E4                P0_42B1B890
SYSTem:PRODuction:KEYBoard:MAXimum                   #0878                GET 4131D404
SYSTem:PRODuction:KNOB                               #0865  SET 4131D1C4                P0_42B1B890
SYSTem:PRODuction:KNOB:MAXimum                       #0866                GET 4131D210
SYSTem:PRODuction:LAN:MACaddress                     #0849  SET 4131D054  GET 4131D0A0  P1_UInt8
SYSTem:PRODuction:LAN:RESet                          #0850  SET 4131D0EC
SYSTem:PRODuction:LICense:ID                         #0853                GET 4131D10C
SYSTem:PRODuction:LICense:INSTall                    #0854  SET 4131D118                P1_FileDef
SYSTem:PRODuction:LUG                                #0851  SET 4131D0F0  GET 4131D0FC  P0_42B1B84C
SYSTem:PRODuction:MLOCkout                           #0876  SET 4131D3CC  GET 4131D3D8  P1_BoolNrf
SYSTem:PRODuction:MNUMber                            #0845  SET 4131D000  GET 4131D00C  P1_String
SYSTem:PRODuction:MOUSe:CLICk                        #0872  SET 4131D348                P0_42B1B890
SYSTem:PRODuction:MOUSe:DRAG                         #0871  SET 4131D2B4                P0_42B1B890
SYSTem:PRODuction:MOUSe:MOVE                         #0870  SET 4131D268                P0_42B1B890
SYSTem:PRODuction:MOUSe:SCRoll                       #0873  SET 4131D394                P0_42B1B890
SYSTem:PRODuction:MOUSe:X:MAXimum                    #0874                GET 4131D3B4
SYSTem:PRODuction:MOUSe:Y:MAXimum                    #0875                GET 4131D3C0
SYSTem:PRODuction:NAND:BBLocks                       #0861                GET 4131D16C
SYSTem:PRODuction:RPRocess                           #0858  SET 4131D148                P1_String
SYSTem:PRODuction:SEAL                               #0844  SET 4131CFF0  GET 4131CFF4
SYSTem:PRODuction:SERase                             #0852  SET 4131D108
SYSTem:PRODuction:SNUMber                            #0846  SET 4131D018  GET 4131D024  P1_String
SYSTem:PRODuction:SSCRipt                            #0848  SET 4131D03C  GET 4131D048  P1_String
SYSTem:PRODuction:TFRequency                         #0843                GET 4131CFD8
SYSTem:PRODuction:UPLoad                             #0855  SET 4131D11C                P1_String
SYSTem:PRODuction:USB:HOST                           #0860                GET 4131D160
SYSTem:PROTection:LOCK                               #0836  SET 4131CF28  GET 4131CF38  P1_BoolNrf
SYSTem:RLOGger                                       #0817  SET 4131CCF4                P1_BoolNrf
SYSTem:RLOGger:CLEar                                 #0824  SET 4131CE0C
SYSTem:RLOGger:DATA                                  #0825                GET 4131CE1C
SYSTem:RLOGger:DESTination                           #0818  SET 4131CD4C  GET 4131CD5C  P0_42B1B7DC
SYSTem:RLOGger:DISPlay                               #0823  SET 4131CDE8  GET 4131CDF8  P1_BoolNrf
SYSTem:RLOGger:FNAMe                                 #0819  SET 4131CD70  GET 4131CD7C  P1_String
SYSTem:RLOGger:STATe                                 #0821  SET 4131CDAC  GET 4131CDB8  P1_BoolNrf
SYSTem:RLOGger:TRANsparent                           #0822  SET 4131CDC4  GET 4131CDD4  P1_BoolNrf
SYSTem:RLOGger:WMODe                                 #0820  SET 4131CD88  GET 4131CD98  P0_42B1B7F4
SYSTem:SETup                                         #0811  SET 4131CC18  GET 411F2150  P1_SysSDef
SYSTem:SHUTdown                                      #0840  SET 4131CFAC
SYSTem:SIDNstring                                    #0837  SET 4131CF4C  GET 4131CF58  P1_String
SYSTem:SIDNstring                                    #0837  SET 4131CF4C  GET 4131CF58  P1_String
SYSTem:SPLash                                        #0906  SET 4131D598  GET 4131D5A8  P0_42B1B7BC
SYSTem:TIME                                          #0835  SET 4131CEF0  GET 4131CF0C  P1_Int16
SYSTem:TOUCh                                         #0839  SET 4131CF88  GET 4131CF98  P1_BoolNrf
TEMPerature                                          #0435                GET 41315DEC
TER                                                  #0430                GET 41315D3C
TEST:DSTart                                          #0080  SET 413106A0
TEST:RESult                                          #0079                GET 4131069C
TEST:STARt                                           #0077  SET 41310684
TEST:STATus                                          #0078                GET 41310688
TIMebase                                             #0908                GET 4131D5E0
TIMebase:MAIN:DELay                                  #0914  SET 4131D690  GET 4131D6A0  P1_Float64
TIMebase:MAIN:POSition                               #0914  SET 4131D690  GET 4131D6A0  P1_Float64
TIMebase:MAIN:RANGe                                  #0913  SET 4131D66C  GET 4131D67C  P1_Float64
TIMebase:MAIN:SCALe                                  #0915  SET 4131D6B4  GET 4131D6C4  P1_Float64
TIMebase:MODE                                        #0909  SET 4131D5F4  GET 4131D600  P0_42B1B780
TIMebase:REF                                         #0910  SET 4131D60C  GET 4131D61C  P0_42B1B7A4
TIMebase:REF:LOCation                                #0911  SET 4131D630  GET 4131D640  P1_Float64
TIMebase:REFClock                                    #0912  SET 4131D654  GET 4131D660  P1_BoolNrf
TIMebase:REFERENCE                                   #0910  SET 4131D60C  GET 4131D61C  P0_42B1B7A4
TIMebase:REFERENCE:LOCation                          #0911  SET 4131D630  GET 4131D640  P1_Float64
TIMebase:SETup                                       #0908                GET 4131D5E0
TIMebase:VERNier                                     #0919  SET 4131D744  GET 4131D754  P1_BoolNrf
TIMebase:WINDow:DELay                                #0917  SET 4131D6FC  GET 4131D70C  P1_Float64
TIMebase:WINDow:POSition                             #0917  SET 4131D6FC  GET 4131D70C  P1_Float64
TIMebase:WINDow:RANGe                                #0916  SET 4131D6D8  GET 4131D6E8  P1_Float64
TIMebase:WINDow:SCALe                                #0918  SET 4131D720  GET 4131D730  P1_Float64
TRG                                                  #0012  SET 4130FEC4
TRIGger                                              #0993                GET 4131EC40
TRIGger:A                                            #1088                GET 4131FD18
TRIGger:A:EDGe                                       #1123                GET 4131FB30
TRIGger:A:EDGe:COUPling                              #1124  SET 4131FB3C  GET 4131FB48  P0_42B1A194
TRIGger:A:EDGe:SLOpe                                 #1125  SET 4131FB54  GET 4131FB60  P0_42B1A168
TRIGger:A:EDGe:SOUrce                                #1126  SET 4131FB6C  GET 4131FB78  P0_42B1A148
TRIGger:A:HOL                                        #1130                GET 4131FBE8
TRIGger:A:HOL:TIMe                                   #1131  SET 4131FBF4  GET 4131FBE8  P0_42B1EC44
TRIGger:A:HOLDO:VALue                                #1132  SET 4131FBF4  GET 4131FBE8  P0_42B1EC44
TRIGger:A:HOLDOFF                                    #1130                GET 4131FBE8
TRIGger:A:HOLDOFF:TIMe                               #1131  SET 4131FBF4  GET 4131FBE8  P0_42B1EC44
TRIGger:A:LEVel                                      #1127  SET 4131FB84  GET 4131FBAC  P0_42B1A100
TRIGger:A:LOGIc:CLAss                                #1119  SET 4131FAD0  GET 4131FADC  P0_42B19F0C
TRIGger:A:LOGIc:INPUT1:LOGICLevel                    #1117  SET 4131FAA4  GET 4131FAB4  P0_42B19EF4
TRIGger:A:LOGIc:INPUT1:SLOpe                         #1115  SET 4131FA30  GET 4131FA40  P0_42B1A168
TRIGger:A:LOGIc:INPUT1:SOUrce                        #1114  SET 4131FA10  GET 4131FA20  P0_42B1A450
TRIGger:A:LOGIc:INPUT1:THReshold                     #1116  SET 4131FA50  GET 4131FA94  P0_42B1A060
TRIGger:A:LOGIc:INPUT2:LOGICLevel                    #1117  SET 4131FAA4  GET 4131FAB4  P0_42B19EF4
TRIGger:A:LOGIc:INPUT2:SLOpe                         #1115  SET 4131FA30  GET 4131FA40  P0_42B1A168
TRIGger:A:LOGIc:INPUT2:SOUrce                        #1114  SET 4131FA10  GET 4131FA20  P0_42B1A450
TRIGger:A:LOGIc:INPUT2:THReshold                     #1116  SET 4131FA50  GET 4131FA94  P0_42B1A060
TRIGger:A:LOGIc:PATtern:DELTATime                    #1118  SET 4131F96C  GET 4131FAC4  P0_42B1EC44
TRIGger:A:LOGIc:PATtern:FUNCtion                     #1121  SET 4131FB00  GET 4131FB0C  P0_42B19F38
TRIGger:A:LOGIc:PATtern:WHEn                         #1120  SET 4131FAE8  GET 4131FAF4  P0_42B1A048
TRIGger:A:LOGIc:STATE:WHEn                           #1122  SET 4131FB18  GET 4131FB24  P0_42B1A048
TRIGger:A:MODe                                       #1128  SET 4131FBB8  GET 4131FBC4  P0_42B1A0E8
TRIGger:A:PULse:CLAss                                #1089  SET 4131F7C4  GET 4131F7D0  P0_42B1A0A0
TRIGger:A:PULse:RUNT:POLarity                        #1098  SET 4131F8A0  GET 4131F8AC  P0_42B1A080
TRIGger:A:PULse:RUNT:THReshold                       #1099                GET 4131F8B8
TRIGger:A:PULse:RUNT:THReshold:BOTh                  #1100  SET 4131F8C4                P0_42B1A060
TRIGger:A:PULse:RUNT:THReshold:HIGH                  #1101  SET 4131F8D0  GET 4131F8E0  P0_42B1EC44
TRIGger:A:PULse:RUNT:THReshold:LOW                   #1102  SET 4131F8EC  GET 4131F8FC  P0_42B1EC44
TRIGger:A:PULse:RUNT:WHEn                            #1103  SET 4131F908  GET 4131F914  P0_42B1A048
TRIGger:A:PULse:RUNT:WIDth                           #1104  SET 4131F920  GET 4131F930  P0_42B1EC44
TRIGger:A:PULse:SLEWRate:DELTATime                   #1091  SET 4131F7F4  GET 4131F804  P0_42B1EC44
TRIGger:A:PULse:SLEWRate:POLarity                    #1094  SET 4131F844  GET 4131F850  P0_42B1A080
TRIGger:A:PULse:SLEWRate:SLEWRate                    #1092  SET 4131F810  GET 4131F820  P0_42B1EC44
TRIGger:A:PULse:SLEWRate:THReshold:BOTh              #1095  SET 4131F85C                P0_42B1A060
TRIGger:A:PULse:SLEWRate:THReshold:HIGH              #1096  SET 4131F868  GET 4131F878  P0_42B1EC44
TRIGger:A:PULse:SLEWRate:THReshold:LOW               #1097  SET 4131F884  GET 4131F894  P0_42B1EC44
TRIGger:A:PULse:SLEWRate:WHEn                        #1093  SET 4131F82C  GET 4131F838  P0_42B1A00C
TRIGger:A:PULse:SOUrce                               #1090  SET 4131F7DC  GET 4131F7E8  P0_42B1A148
TRIGger:A:PULse:WIDth:POLarity                       #1105  SET 4131F93C  GET 4131F948  P0_42B1A080
TRIGger:A:PULse:WIDth:WHEn                           #1106  SET 4131F954  GET 4131F960  P0_42B1A048
TRIGger:A:PULse:WIDth:WIDth                          #1107  SET 4131F96C  GET 4131FAC4  P0_42B1EC44
TRIGger:A:TYPe                                       #1129  SET 4131FBD0  GET 4131FBDC  P0_42B1A0D0
TRIGger:A:VIDeo:FIELD                                #1112  SET 4131F9E0  GET 4131F9EC  P0_42B19F74
TRIGger:A:VIDeo:HDTV:FORMat                          #1109  SET 4131F994  GET 4131F9A0  P0_42B19FE0
TRIGger:A:VIDeo:HOLdoff:FIELD                        #1111  SET 4131F9C4  GET 4131F9D4  P0_42B1EC44
TRIGger:A:VIDeo:LINE                                 #1113  SET 4131F9F8  GET 4131FA04  P1_Int32
TRIGger:A:VIDeo:SOUrce                               #1108  SET 4131F97C  GET 4131F988  P0_42B1A148
TRIGger:A:VIDeo:STANdard                             #1110  SET 4131F9AC  GET 4131F9B8  P0_42B19FA4
TRIGger:A:VIDeo:SYStem                               #1110  SET 4131F9AC  GET 4131F9B8  P0_42B19FA4
TRIGger:DELay:ARM:SLOPe                              #0962  SET 4131E268  GET 4131E278  P0_42B1B2F0
TRIGger:DELay:ARM:SOURce                             #0961  SET 4131E244  GET 4131E254  P0_42B1B288
TRIGger:DELay:TDELay:TIME                            #0966  SET 4131E2F8  GET 4131E308  P1_Float64
TRIGger:DELay:TRIGger:COUNt                          #0965  SET 4131E2D4  GET 4131E2E4  P1_Int32
TRIGger:DELay:TRIGger:SLOPe                          #0964  SET 4131E2B0  GET 4131E2C0  P0_42B1B2F0
TRIGger:DELay:TRIGger:SOURce                         #0963  SET 4131E28C  GET 4131E29C  P0_42B1B288
TRIGger:EBURst:COUNt                                 #1015  SET 4131F084  GET 4131F0C4  P0_42B1EC44
TRIGger:EBURst:IDLE                                  #1014  SET 4131F008  GET 4131F048  P1_Float64
TRIGger:EBURst:SLOPe                                 #1013  SET 4131EF8C  GET 4131EFCC  P0_42B1B2F0
TRIGger:EBURst:SOURce                                #1016  SET 4131F0D0  GET 4131F0E0  P0_42B1B288
TRIGger:EDGE:COUPling                                #1007  SET 4131EEB4  GET 4131EEC4  P0_42B1B310
TRIGger:EDGE:LEVel                                   #1008  SET 4131ED6C  GET 4131EDD8  P0_42B1B10C
TRIGger:EDGE:RANDom                                  #1012  SET 4131EF38  GET 4131EF48  P1_BoolNrf
TRIGger:EDGE:REJect                                  #1009  SET 4131EED8  GET 4131EEE4  P0_42B1AF3C
TRIGger:EDGE:SLOPe                                   #1010  SET 4131EEF0  GET 4131EF00  P0_42B1B2E0
TRIGger:EDGE:SOURce                                  #1011  SET 4131EF14  GET 4131EF24  P0_42B1B288
TRIGger:FORCe                                        #1002  SET 4131ED5C
TRIGger:GLITch:GREaterthan                           #0924  SET 4131D8B0  GET 4131D8C0  P1_Float64
TRIGger:GLITch:LESSthan                              #0925  SET 4131D8D4  GET 4131D8E4  P1_Float64
TRIGger:GLITch:LEVel                                 #0923  SET 4131D818  GET 4131D884  P0_42B1E89C
TRIGger:GLITch:POLarity                              #0928  SET 4131D94C  GET 4131D95C  P0_42B1B2F0
TRIGger:GLITch:QUALifier                             #0926  SET 4131D8F8  GET 4131D908  P0_42B1B718
TRIGger:GLITch:RANGe                                 #0927  SET 4131D91C  GET 4131D938  P1_Float64
TRIGger:GLITch:SOURce                                #0929  SET 4131D970  GET 4131D980  P0_42B1B288
TRIGger:HFReject                                     #0994  SET 4131EC54  GET 4131EC64  P1_BoolNrf
TRIGger:HOLDoff                                      #0995  SET 4131EC78  GET 4131FBE8  P1_Float64
TRIGger:HOLDoff:MAXimum                              #0998  SET 4131ECD0  GET 4131ECE0  P1_Float64
TRIGger:HOLDoff:MINimum                              #0997  SET 4131ECAC  GET 4131ECBC  P1_Float64
TRIGger:HOLDoff:RANDom                               #0996  SET 4131EC88  GET 4131EC98  P1_BoolNrf
TRIGger:JFRee                                        #1018  SET 4131F158  GET 4131F168  P1_BoolNrf
TRIGger:LEVel                                        #1003  SET 4131ED6C  GET 4131EDD8  P0_42B1B10C
TRIGger:LEVel:ASETup                                 #1006  SET 4131EEA4
TRIGger:LEVel:HIGH                                   #1004  SET 4131EE04  GET 4131EE40  P0_42B1B10C
TRIGger:LEVel:LOW                                    #1005  SET 4131EE54  GET 4131EE90  P0_42B1B10C
TRIGger:MAIn                                         #1088                GET 4131FD18
TRIGger:MAIn:EDGe                                    #1123                GET 4131FB30
TRIGger:MAIn:EDGe:COUPling                           #1124  SET 4131FB3C  GET 4131FB48  P0_42B1A194
TRIGger:MAIn:EDGe:SLOpe                              #1125  SET 4131FB54  GET 4131FB60  P0_42B1A168
TRIGger:MAIn:EDGe:SOUrce                             #1126  SET 4131FB6C  GET 4131FB78  P0_42B1A148
TRIGger:MAIn:HOL                                     #1130                GET 4131FBE8
TRIGger:MAIn:HOL:TIMe                                #1131  SET 4131FBF4  GET 4131FBE8  P0_42B1EC44
TRIGger:MAIn:HOLDO:VALue                             #1132  SET 4131FBF4  GET 4131FBE8  P0_42B1EC44
TRIGger:MAIn:HOLDOFF                                 #1130                GET 4131FBE8
TRIGger:MAIn:HOLDOFF:TIMe                            #1131  SET 4131FBF4  GET 4131FBE8  P0_42B1EC44
TRIGger:MAIn:LEVel                                   #1127  SET 4131FB84  GET 4131FBAC  P0_42B1A100
TRIGger:MAIn:LOGIc:CLAss                             #1119  SET 4131FAD0  GET 4131FADC  P0_42B19F0C
TRIGger:MAIn:LOGIc:INPUT1:LOGICLevel                 #1117  SET 4131FAA4  GET 4131FAB4  P0_42B19EF4
TRIGger:MAIn:LOGIc:INPUT1:SLOpe                      #1115  SET 4131FA30  GET 4131FA40  P0_42B1A168
TRIGger:MAIn:LOGIc:INPUT1:SOUrce                     #1114  SET 4131FA10  GET 4131FA20  P0_42B1A450
TRIGger:MAIn:LOGIc:INPUT1:THReshold                  #1116  SET 4131FA50  GET 4131FA94  P0_42B1A060
TRIGger:MAIn:LOGIc:INPUT2:LOGICLevel                 #1117  SET 4131FAA4  GET 4131FAB4  P0_42B19EF4
TRIGger:MAIn:LOGIc:INPUT2:SLOpe                      #1115  SET 4131FA30  GET 4131FA40  P0_42B1A168
TRIGger:MAIn:LOGIc:INPUT2:SOUrce                     #1114  SET 4131FA10  GET 4131FA20  P0_42B1A450
TRIGger:MAIn:LOGIc:INPUT2:THReshold                  #1116  SET 4131FA50  GET 4131FA94  P0_42B1A060
TRIGger:MAIn:LOGIc:PATtern:DELTATime                 #1118  SET 4131F96C  GET 4131FAC4  P0_42B1EC44
TRIGger:MAIn:LOGIc:PATtern:FUNCtion                  #1121  SET 4131FB00  GET 4131FB0C  P0_42B19F38
TRIGger:MAIn:LOGIc:PATtern:WHEn                      #1120  SET 4131FAE8  GET 4131FAF4  P0_42B1A048
TRIGger:MAIn:LOGIc:STATE:WHEn                        #1122  SET 4131FB18  GET 4131FB24  P0_42B1A048
TRIGger:MAIn:MODe                                    #1128  SET 4131FBB8  GET 4131FBC4  P0_42B1A0E8
TRIGger:MAIn:PULse:CLAss                             #1089  SET 4131F7C4  GET 4131F7D0  P0_42B1A0A0
TRIGger:MAIn:PULse:RUNT:POLarity                     #1098  SET 4131F8A0  GET 4131F8AC  P0_42B1A080
TRIGger:MAIn:PULse:RUNT:THReshold                    #1099                GET 4131F8B8
TRIGger:MAIn:PULse:RUNT:THReshold:BOTh               #1100  SET 4131F8C4                P0_42B1A060
TRIGger:MAIn:PULse:RUNT:THReshold:HIGH               #1101  SET 4131F8D0  GET 4131F8E0  P0_42B1EC44
TRIGger:MAIn:PULse:RUNT:THReshold:LOW                #1102  SET 4131F8EC  GET 4131F8FC  P0_42B1EC44
TRIGger:MAIn:PULse:RUNT:WHEn                         #1103  SET 4131F908  GET 4131F914  P0_42B1A048
TRIGger:MAIn:PULse:RUNT:WIDth                        #1104  SET 4131F920  GET 4131F930  P0_42B1EC44
TRIGger:MAIn:PULse:SLEWRate:DELTATime                #1091  SET 4131F7F4  GET 4131F804  P0_42B1EC44
TRIGger:MAIn:PULse:SLEWRate:POLarity                 #1094  SET 4131F844  GET 4131F850  P0_42B1A080
TRIGger:MAIn:PULse:SLEWRate:SLEWRate                 #1092  SET 4131F810  GET 4131F820  P0_42B1EC44
TRIGger:MAIn:PULse:SLEWRate:THReshold:BOTh           #1095  SET 4131F85C                P0_42B1A060
TRIGger:MAIn:PULse:SLEWRate:THReshold:HIGH           #1096  SET 4131F868  GET 4131F878  P0_42B1EC44
TRIGger:MAIn:PULse:SLEWRate:THReshold:LOW            #1097  SET 4131F884  GET 4131F894  P0_42B1EC44
TRIGger:MAIn:PULse:SLEWRate:WHEn                     #1093  SET 4131F82C  GET 4131F838  P0_42B1A00C
TRIGger:MAIn:PULse:SOUrce                            #1090  SET 4131F7DC  GET 4131F7E8  P0_42B1A148
TRIGger:MAIn:PULse:WIDth:POLarity                    #1105  SET 4131F93C  GET 4131F948  P0_42B1A080
TRIGger:MAIn:PULse:WIDth:WHEn                        #1106  SET 4131F954  GET 4131F960  P0_42B1A048
TRIGger:MAIn:PULse:WIDth:WIDth                       #1107  SET 4131F96C  GET 4131FAC4  P0_42B1EC44
TRIGger:MAIn:TYPe                                    #1129  SET 4131FBD0  GET 4131FBDC  P0_42B1A0D0
TRIGger:MAIn:VIDeo:FIELD                             #1112  SET 4131F9E0  GET 4131F9EC  P0_42B19F74
TRIGger:MAIn:VIDeo:HDTV:FORMat                       #1109  SET 4131F994  GET 4131F9A0  P0_42B19FE0
TRIGger:MAIn:VIDeo:HOLdoff:FIELD                     #1111  SET 4131F9C4  GET 4131F9D4  P0_42B1EC44
TRIGger:MAIn:VIDeo:LINE                              #1113  SET 4131F9F8  GET 4131FA04  P1_Int32
TRIGger:MAIn:VIDeo:SOUrce                            #1108  SET 4131F97C  GET 4131F988  P0_42B1A148
TRIGger:MAIn:VIDeo:STANdard                          #1110  SET 4131F9AC  GET 4131F9B8  P0_42B19FA4
TRIGger:MAIn:VIDeo:SYStem                            #1110  SET 4131F9AC  GET 4131F9B8  P0_42B19FA4
TRIGger:MODE                                         #0999  SET 4131ECF4  GET 4131ED00  P0_42B1AFB0
TRIGger:NFC:AEVent                                   #0987  SET 4131EA68  GET 4131EAA8  P0_42B1B328
TRIGger:NFC:ATTime                                   #0988                GET 4131EAB4
TRIGger:NFC:DMODe                                    #0985  SET 4131E970  GET 4131E9B0  P0_42B1B39C
TRIGger:NFC:RPOLarity                                #0989  SET 4131EAF0  GET 4131EB30  P1_BoolNrf
TRIGger:NFC:SOURce                                   #0983  SET 4131E878  GET 4131E8B8  P0_42B1A6C8
TRIGger:NFC:STANdard                                 #0984  SET 4131E8F4  GET 4131E934  P0_42B1B3CC
TRIGger:NFC:TEVent                                   #0986  SET 4131E9EC  GET 4131EA2C  P0_42B1B384
TRIGger:NFC:TIMeout                                  #0990                GET 4131EB3C
TRIGger:NFC:TIMeout:ENABle                           #0992  SET 4131EBF4  GET 4131EC34  P1_BoolNrf
TRIGger:NFC:TIMeout:TIME                             #0991  SET 4131EB78  GET 4131EBB8  P1_Float64
TRIGger:NREJect                                      #1001  SET 4131ED38  GET 4131ED48  P1_BoolNrf
TRIGger:OR                                           #0960  SET 4131E22C  GET 4131E238  P1_String
TRIGger:PATTern                                      #0920  SET 4131D768  GET 4131D7C0  P1_String
TRIGger:PATTern:FORMat                               #0921  SET 4131D7DC  GET 4131D7E8  P0_42B1B4F4
TRIGger:PATTern:GREaterthan                          #0924  SET 4131D8B0  GET 4131D8C0  P1_Float64
TRIGger:PATTern:LESSthan                             #0925  SET 4131D8D4  GET 4131D8E4  P1_Float64
TRIGger:PATTern:QUALifier                            #0922  SET 4131D7F4  GET 4131D804  P0_42B1B750
TRIGger:PATTern:RANGe                                #0927  SET 4131D91C  GET 4131D938  P1_Float64
TRIGger:PXI:MAL0:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL1:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL2:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL3:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL4:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL5:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL6:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL7:ENABle                              #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MAL:ENABle                               #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE0:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE1:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE2:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE3:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE4:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE5:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE6:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE7:ENABle                           #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MALINE:ENABle                            #0977  SET 4131E5BC  GET 4131E5CC  P1_BoolNrf
TRIGger:PXI:MODE                                     #0973  SET 4131E454  GET 4131E494  P0_42B1B4A4
TRIGger:PXI:MSLot                                    #0974  SET 4131E4A0  GET 4131E4B0  P1_Int32
TRIGger:PXI:SALine                                   #0976  SET 4131E570  GET 4131E5B0  P0_42B1B484
TRIGger:PXI:SYNC                                     #0978  SET 4131E60C  GET 4131E64C  P1_BoolNrf
TRIGger:PXI:TLINe                                    #0975  SET 4131E4F4  GET 4131E534  P0_42B1B484
TRIGger:RUNT:POLarity                                #0930  SET 4131D9C4  GET 4131DA04  P0_42B1B2E0
TRIGger:RUNT:QUALifier                               #0931  SET 4131DA40  GET 4131DA80  P0_42B1B718
TRIGger:RUNT:SOURce                                  #0933  SET 4131DB38  GET 4131DB78  P0_42B1B288
TRIGger:RUNT:TIME                                    #0932  SET 4131DABC  GET 4131DAFC  P1_Float64
TRIGger:SEQuence:COUNt                               #0943  SET 4131DCF8  GET 4131DD38  P1_Int32
TRIGger:SEQuence:EDGE1                               #0944  SET 4131DD44  GET 4131DD5C  P0_42B1AF1C  <1>
TRIGger:SEQuence:EDGE2                               #0944  SET 4131DD44  GET 4131DD5C  P0_42B1AF1C  <2>
TRIGger:SEQuence:FIND                                #0945  SET 4131DD74  GET 4131DDCC  P0_42B1B6EC
TRIGger:SEQuence:PATT1                               #0946  SET 4131DDE8  GET 4131DDF8  P1_String    <1>
TRIGger:SEQuence:PATT2                               #0946  SET 4131DDE8  GET 4131DDF8  P1_String    <2>
TRIGger:SEQuence:PATTERN1                            #0946  SET 4131DDE8  GET 4131DDF8  P1_String    <1>
TRIGger:SEQuence:PATTERN2                            #0946  SET 4131DDE8  GET 4131DDF8  P1_String    <2>
TRIGger:SEQuence:RESet                               #0947  SET 4131DE08  GET 4131DE60  P0_42B1B670
TRIGger:SEQuence:TIMer                               #0948  SET 4131DEAC  GET 4131DEEC  P1_Float64
TRIGger:SEQuence:TRIGger                             #0949  SET 4131DEF8  GET 4131DF50  P0_42B1B6C8
TRIGger:SETup                                        #0993                GET 4131EC40
TRIGger:SHOLd:SLOPe                                  #0938  SET 4131DC14  GET 4131DC24  P0_42B1B2F0
TRIGger:SHOLd:SOURce:CLOCk                           #0941  SET 4131DC80  GET 4131DC90  P0_42B1B288
TRIGger:SHOLd:SOURce:DATA                            #0942  SET 4131DCA4  GET 4131DCB4  P0_42B1B288
TRIGger:SHOLd:TIME:HOLD                              #0940  SET 4131DC5C  GET 4131DC6C  P1_Float64
TRIGger:SHOLd:TIME:SETup                             #0939  SET 4131DC38  GET 4131DC48  P1_Float64
TRIGger:SWEep                                        #1000  SET 4131ED14  GET 4131ED24  P0_42B1B2A8
TRIGger:THReshold                                    #1017  SET 4131F0F4  GET 4131F13C  P0_42B1AD88
TRIGger:TRANsition:QUALifier                         #0935  SET 4131DBA8  GET 4131DBB8  P0_42B1B718
TRIGger:TRANsition:SLOPe                             #0934  SET 4131DB84  GET 4131DB94  P0_42B1B2F0
TRIGger:TRANsition:SOURce                            #0937  SET 4131DBF0  GET 4131DC00  P0_42B1B288
TRIGger:TRANsition:TIME                              #0936  SET 4131DBCC  GET 4131DBDC  P1_Float64
TRIGger:TV:LINe                                      #0950  SET 4131DF6C  GET 4131DF7C  P1_Int32
TRIGger:TV:MODE                                      #0951  SET 4131DF90  GET 4131DFA0  P0_42B1B610
TRIGger:TV:POLarity                                  #0952  SET 4131DFB4  GET 4131DFC4  P0_42B1B2F0
TRIGger:TV:RAW                                       #0955  SET 4131E018  GET 4131E028  P1_BoolNrf
TRIGger:TV:SOURce                                    #0954  SET 4131DFFC  GET 4131E00C  P0_42B1AB64
TRIGger:TV:STANdard                                  #0953  SET 4131DFD8  GET 4131DFE8  P0_42B1B580
TRIGger:TV:TVMode                                    #0951  SET 4131DF90  GET 4131DFA0  P0_42B1B610
TRIGger:TV:UDTV:ENUMber                              #0956  SET 4131E06C  GET 4131E0AC  P1_Int32
TRIGger:TV:UDTV:HSYNc                                #0957  SET 4131E0E8  GET 4131E128  P1_BoolNrf
TRIGger:TV:UDTV:HTIMe                                #0958  SET 4131E164  GET 4131E1A4  P1_Float64
TRIGger:TV:UDTV:PGTHan                               #0959  SET 4131E1E0  GET 4131E220  P1_Float64
TRIGger:USB:SOURce:DMINus                            #0981  SET 4131E780  GET 4131E7C0  P0_42B1B288
TRIGger:USB:SOURce:DPLus                             #0982  SET 4131E7FC  GET 4131E83C  P0_42B1B288
TRIGger:USB:SPEed                                    #0979  SET 4131E688  GET 4131E6C8  P0_42B1B3E4
TRIGger:USB:TRIGger                                  #0980  SET 4131E704  GET 4131E744  P0_42B1B410
TRIGger:ZONE1:MODE                                   #0969  SET 4131E364  GET 4131E374  P0_42B1B4DC
TRIGger:ZONE1:PLACement                              #0972  SET 4131E3B4  GET 4131E414  P1_Float64
TRIGger:ZONE1:STATe                                  #0970  SET 4131E384  GET 4131E394  P1_BoolNrf
TRIGger:ZONE1:VALidity                               #0971                GET 4131E3A4
TRIGger:ZONE2:MODE                                   #0969  SET 4131E364  GET 4131E374  P0_42B1B4DC
TRIGger:ZONE2:PLACement                              #0972  SET 4131E3B4  GET 4131E414  P1_Float64
TRIGger:ZONE2:STATe                                  #0970  SET 4131E384  GET 4131E394  P1_BoolNrf
TRIGger:ZONE2:VALidity                               #0971                GET 4131E3A4
TRIGger:ZONE:SOURce                                  #0967  SET 4131E31C  GET 4131E32C  P0_42B1AB64
TRIGger:ZONE:STATe                                   #0968  SET 4131E340  GET 4131E350  P1_BoolNrf
TST                                                  #0014                GET 4130FED8
VERBose                                              #1086  SET 4131F7B4  GET 4131F7A4  P1_BoolNrf
VERSion                                              #0437                GET 41315E04
VIEW                                                 #0436  SET 41315DF8  GET 41315DD8  P0_42B1CD60
WAI                                                  #0015  SET 4130FEE4
WAVeform:BYTeorder                                   #1020  SET 4131F194  GET 4131F1A0  P0_42B1ACD0
WAVeform:COUNt                                       #1021                GET 4131F1AC
WAVeform:DATA                                        #1022                GET 412119B0
WAVeform:FORMat                                      #1023  SET 4131F1B8  GET 4131F1C4  P0_42B1ACFC
WAVeform:POINts                                      #1024  SET 4131F1D0  GET 4131F21C  P0_42B1ACC8
WAVeform:POINts:DECimation                           #1025  SET 4131F248  GET 4131F254  P0_42B1EC44
WAVeform:POINts:MODE                                 #1026  SET 4131F260  GET 4131F26C  P0_42B1ACC8
WAVeform:PREamble                                    #1027                GET 4131F278
WAVeform:SEGMented:COUNt                             #1039                GET 4131F3A8
WAVeform:SEGMented:TTAG                              #1040                GET 4131F3B4
WAVeform:SETup                                       #1019                GET 4131F17C
WAVeform:SOURce                                      #1028  SET 4131F2F4  GET 4131F300  P0_42B1ACB8
WAVeform:SOURce:SUBSource                            #1029  SET 4131F30C  GET 4131F318  P0_42B1AB7C
WAVeform:TYPE                                        #1030                GET 4131F324
WAVeform:UNSigned                                    #1031  SET 4131F330  GET 4131F33C  P1_BoolNrf
WAVeform:VEXPand                                     #0838  SET 4131CF64  GET 4131CF74  P0_42B1B82C
WAVeform:VIEW                                        #1032  SET 4131F348  GET 4131F354  P0_42B1ACD8
WAVeform:XINCrement                                  #1033                GET 4131F360
WAVeform:XORigin                                     #1034                GET 4131F36C
WAVeform:XREFerence                                  #1035                GET 4131F378
WAVeform:YINCrement                                  #1036                GET 4131F384
WAVeform:YORigin                                     #1037                GET 4131F390
WAVeform:YREFerence                                  #1038                GET 4131F39C
WFMPre:BIT_Nr                                        #1162  SET 4131FEC0  GET 4131FECC  P0_42B1EC44
WFMPre:BN_Fmt                                        #1164  SET 4131FED8  GET 4131FEE4  P0_42B19DE4
WFMPre:BYT_Nr                                        #1163  SET 4131FE78  GET 4131FE84  P0_42B1EC44
WFMPre:BYT_Or                                        #1165  SET 4131F194  GET 4131F1A0  P0_42B19DCC
WFMPre:CH1:NR_Pt                                     #1177  SET 4132001C  GET 4131FF78  P0_42B1EC44
WFMPre:CH1:PT_Fmt                                    #1178  SET 4131FF88  GET 4131FF98  P0_42B19D9C
WFMPre:CH1:PT_Off                                    #1179  SET 4131FFA8  GET 4131FFB8  P0_42B1EC44
WFMPre:CH1:XINcr                                     #1180  SET 4131FFD8  GET 4131FFC8  P0_42B1EC44
WFMPre:CH1:XZEro                                     #1181  SET 4131FFD8  GET 4131FFEC  P0_42B1EC44
WFMPre:CH1:YMUlt                                     #1182  SET 4132001C  GET 4131FFFC  P0_42B1EC44
WFMPre:CH1:YOFf                                      #1183  SET 4131FFD8  GET 4132000C  P0_42B1EC44
WFMPre:CH1:YZEro                                     #1184  SET 4132001C  GET 4132002C  P0_42B1EC44
WFMPre:CH2:NR_Pt                                     #1177  SET 4132001C  GET 4131FF78  P0_42B1EC44
WFMPre:CH2:PT_Fmt                                    #1178  SET 4131FF88  GET 4131FF98  P0_42B19D9C
WFMPre:CH2:PT_Off                                    #1179  SET 4131FFA8  GET 4131FFB8  P0_42B1EC44
WFMPre:CH2:XINcr                                     #1180  SET 4131FFD8  GET 4131FFC8  P0_42B1EC44
WFMPre:CH2:XZEro                                     #1181  SET 4131FFD8  GET 4131FFEC  P0_42B1EC44
WFMPre:CH2:YMUlt                                     #1182  SET 4132001C  GET 4131FFFC  P0_42B1EC44
WFMPre:CH2:YOFf                                      #1183  SET 4131FFD8  GET 4132000C  P0_42B1EC44
WFMPre:CH2:YZEro                                     #1184  SET 4132001C  GET 4132002C  P0_42B1EC44
WFMPre:CH3:NR_Pt                                     #1177  SET 4132001C  GET 4131FF78  P0_42B1EC44
WFMPre:CH3:PT_Fmt                                    #1178  SET 4131FF88  GET 4131FF98  P0_42B19D9C
WFMPre:CH3:PT_Off                                    #1179  SET 4131FFA8  GET 4131FFB8  P0_42B1EC44
WFMPre:CH3:XINcr                                     #1180  SET 4131FFD8  GET 4131FFC8  P0_42B1EC44
WFMPre:CH3:XZEro                                     #1181  SET 4131FFD8  GET 4131FFEC  P0_42B1EC44
WFMPre:CH3:YMUlt                                     #1182  SET 4132001C  GET 4131FFFC  P0_42B1EC44
WFMPre:CH3:YOFf                                      #1183  SET 4131FFD8  GET 4132000C  P0_42B1EC44
WFMPre:CH3:YZEro                                     #1184  SET 4132001C  GET 4132002C  P0_42B1EC44
WFMPre:CH4:NR_Pt                                     #1177  SET 4132001C  GET 4131FF78  P0_42B1EC44
WFMPre:CH4:PT_Fmt                                    #1178  SET 4131FF88  GET 4131FF98  P0_42B19D9C
WFMPre:CH4:PT_Off                                    #1179  SET 4131FFA8  GET 4131FFB8  P0_42B1EC44
WFMPre:CH4:XINcr                                     #1180  SET 4131FFD8  GET 4131FFC8  P0_42B1EC44
WFMPre:CH4:XZEro                                     #1181  SET 4131FFD8  GET 4131FFEC  P0_42B1EC44
WFMPre:CH4:YMUlt                                     #1182  SET 4132001C  GET 4131FFFC  P0_42B1EC44
WFMPre:CH4:YOFf                                      #1183  SET 4131FFD8  GET 4132000C  P0_42B1EC44
WFMPre:CH4:YZEro                                     #1184  SET 4132001C  GET 4132002C  P0_42B1EC44
WFMPre:ENCdg                                         #1166  SET 4131FEF0  GET 4131FEFC  P0_42B19DB4
WFMPre:MATH1:NR_Pt                                   #1177  SET 4132001C  GET 4131FF78  P0_42B1EC44
WFMPre:MATH1:PT_Fmt                                  #1178  SET 4131FF88  GET 4131FF98  P0_42B19D9C
WFMPre:MATH1:PT_Off                                  #1179  SET 4131FFA8  GET 4131FFB8  P0_42B1EC44
WFMPre:MATH1:XINcr                                   #1180  SET 4131FFD8  GET 4131FFC8  P0_42B1EC44
WFMPre:MATH1:XZEro                                   #1181  SET 4131FFD8  GET 4131FFEC  P0_42B1EC44
WFMPre:MATH1:YMUlt                                   #1182  SET 4132001C  GET 4131FFFC  P0_42B1EC44
WFMPre:MATH1:YOFf                                    #1183  SET 4131FFD8  GET 4132000C  P0_42B1EC44
WFMPre:MATH1:YZEro                                   #1184  SET 4132001C  GET 4132002C  P0_42B1EC44
WFMPre:MATH:NR_Pt                                    #1177  SET 4132001C  GET 4131FF78  P0_42B1EC44
WFMPre:MATH:PT_Fmt                                   #1178  SET 4131FF88  GET 4131FF98  P0_42B19D9C
WFMPre:MATH:PT_Off                                   #1179  SET 4131FFA8  GET 4131FFB8  P0_42B1EC44
WFMPre:MATH:XINcr                                    #1180  SET 4131FFD8  GET 4131FFC8  P0_42B1EC44
WFMPre:MATH:XZEro                                    #1181  SET 4131FFD8  GET 4131FFEC  P0_42B1EC44
WFMPre:MATH:YMUlt                                    #1182  SET 4132001C  GET 4131FFFC  P0_42B1EC44
WFMPre:MATH:YOFf                                     #1183  SET 4131FFD8  GET 4132000C  P0_42B1EC44
WFMPre:MATH:YZEro                                    #1184  SET 4132001C  GET 4132002C  P0_42B1EC44
WFMPre:NR_Pt                                         #1174  SET 4131FF54  GET 4131FF60  P0_42B1EC44
WFMPre:PT_Fmt                                        #1168  SET 4131FF20  GET 4131FF2C  P0_42B19D9C
WFMPre:PT_Off                                        #1167  SET 4131FF08  GET 4131FF14  P0_42B1EC44
WFMPre:XINcr                                         #1169  SET 4131FF38  GET 4131F360  P0_42B1EC44
WFMPre:XMUlt                                         #1170  SET 4131FF38  GET 4131F360  P0_42B1EC44
WFMPre:XOFf                                          #1171  SET 4131FF38  GET 4131FF48  P0_42B1EC44
WFMPre:XZEro                                         #1172  SET 4131FF38  GET 4131F36C  P0_42B1EC44
WFMPre:YMUlt                                         #1173  SET 4131FF54  GET 4131F384  P0_42B1EC44
WFMPre:YOFf                                          #1175  SET 4131FF38  GET 4131FF6C  P0_42B1EC44
WFMPre:YZEro                                         #1176  SET 4131FF54  GET 4131F390  P0_42B1EC44
WGEN                                                 #1212                GET 413203AC               <0>
WGEN1                                                #1212                GET 413203AC               <0>
WGEN1:ARBitrary:BYTeorder                            #1229  SET 413209C8  GET 413209D4  P0_42B1A940
WGEN1:ARBitrary:DATA                                 #1235  SET 41320AEC                P2_Float32
WGEN1:ARBitrary:DATA:ATTRibute:POINts                #1232                GET 41320AA4
WGEN1:ARBitrary:DATA:CLEar                           #1233  SET 41320AE0
WGEN1:ARBitrary:DATA:DAC                             #1236  SET 41320AF4                P2_Int16
WGEN1:ARBitrary:DATA:FOO                             #1234  SET 41320AE8                P2_Int16
WGEN1:ARBitrary:DATA:POINt                           #1237  SET 41320B2C  GET 41320B6C  P0_42B1EC44
WGEN1:ARBitrary:DATA:VOLTage                         #1238  SET 41320BA8  GET 41320BE8  P1_Float64
WGEN1:ARBitrary:INTerpolate                          #1230  SET 41320A10  GET 41320A50  P1_BoolNrf
WGEN1:ARBitrary:STORe                                #1231  SET 41320A5C                P0_42B1A8F4
WGEN1:FREQuency                                      #1223  SET 413207E4  GET 41320824  P1_Float64
WGEN1:FUNCtion                                       #1219  SET 413205F4  GET 41320634  P0_42B1A9AC
WGEN1:FUNCtion:PULSe:WIDTh                           #1221  SET 413206EC  GET 4132072C  P1_Float64
WGEN1:FUNCtion:RAMP:SYMMetry                         #1222  SET 41320768  GET 413207A8  P0_42B1EC44
WGEN1:FUNCtion:SQUare:DCYCle                         #1220  SET 41320670  GET 413206B0  P0_42B1EC44
WGEN1:MODulation:AM:DEPTh                            #1250  SET 41320F94  GET 41320FD4  P0_42B1EC44
WGEN1:MODulation:AM:FREQuency                        #1249  SET 41320F18  GET 41320F58  P1_Float64
WGEN1:MODulation:FM:DEViation                        #1252  SET 4132108C  GET 413210CC  P1_Float64
WGEN1:MODulation:FM:FREQuency                        #1251  SET 41321010  GET 41321050  P1_Float64
WGEN1:MODulation:FSKey:FREQuency                     #1253  SET 41321108  GET 41321148  P1_Float64
WGEN1:MODulation:FSKey:RATE                          #1254  SET 41321184  GET 413211C4  P1_Float64
WGEN1:MODulation:FUNCtion                            #1247  SET 41320E20  GET 41320E60  P0_42B1A9AC
WGEN1:MODulation:FUNCtion:RAMP:SYMMetry              #1248  SET 41320E9C  GET 41320EDC  P0_42B1EC44
WGEN1:MODulation:NOISe                               #1244  SET 41320CAC  GET 41320CEC  P0_42B1EC44
WGEN1:MODulation:STATe                               #1245  SET 41320D28  GET 41320D68  P1_BoolNrf
WGEN1:MODulation:TYPE                                #1246  SET 41320DA4  GET 41320DE4  P0_42B1A928
WGEN1:OUTPut                                         #1214  SET 413203F8  GET 41320408  P1_BoolNrf
WGEN1:OUTPut:LOAD                                    #1215  SET 41320448  GET 41320488  P0_42B1A958
WGEN1:OUTPut:MODE                                    #1217  SET 41320540  GET 41320580  P0_42B1A8FC
WGEN1:OUTPut:POLarity                                #1216  SET 413204C4  GET 41320504  P0_42B1A908
WGEN1:OUTPut:SINGle                                  #1218  SET 413205BC
WGEN1:PERiod                                         #1224  SET 41320830  GET 4132087C  P0_42B1EC44
WGEN1:RST                                            #1213  SET 413203F0
WGEN1:TRACk                                          #1239  SET 41320BF4  GET 41320C04  P1_BoolNrf
WGEN1:TRACk:AMPLitude                                #1241  SET 41320C34  GET 41320C44  P1_BoolNrf
WGEN1:TRACk:CSIGnal                                  #1242  SET 41320C54
WGEN1:TRACk:FREQuency                                #1240  SET 41320C14  GET 41320C24  P1_BoolNrf
WGEN1:TRACk:PHASe                                    #1243  SET 41320C5C  GET 41320C6C  P0_42B1EC44
WGEN1:VOLTage                                        #1225  SET 413208B8  GET 413208F8  P1_Float64
WGEN1:VOLTage:HIGH                                   #1227  SET 41320980  GET 41320994  P1_Float64
WGEN1:VOLTage:LOW                                    #1228  SET 413209A4  GET 413209B8  P1_Float64
WGEN1:VOLTage:OFFSet                                 #1226  SET 41320934  GET 41320974  P1_Float64
WGEN2                                                #1212                GET 413203AC               <1>
WGEN2:ARBitrary:BYTeorder                            #1229  SET 413209C8  GET 413209D4  P0_42B1A940
WGEN2:ARBitrary:DATA                                 #1235  SET 41320AEC                P2_Float32
WGEN2:ARBitrary:DATA:ATTRibute:POINts                #1232                GET 41320AA4
WGEN2:ARBitrary:DATA:CLEar                           #1233  SET 41320AE0
WGEN2:ARBitrary:DATA:DAC                             #1236  SET 41320AF4                P2_Int16
WGEN2:ARBitrary:DATA:FOO                             #1234  SET 41320AE8                P2_Int16
WGEN2:ARBitrary:DATA:POINt                           #1237  SET 41320B2C  GET 41320B6C  P0_42B1EC44
WGEN2:ARBitrary:DATA:VOLTage                         #1238  SET 41320BA8  GET 41320BE8  P1_Float64
WGEN2:ARBitrary:INTerpolate                          #1230  SET 41320A10  GET 41320A50  P1_BoolNrf
WGEN2:ARBitrary:STORe                                #1231  SET 41320A5C                P0_42B1A8F4
WGEN2:FREQuency                                      #1223  SET 413207E4  GET 41320824  P1_Float64
WGEN2:FUNCtion                                       #1219  SET 413205F4  GET 41320634  P0_42B1A9AC
WGEN2:FUNCtion:PULSe:WIDTh                           #1221  SET 413206EC  GET 4132072C  P1_Float64
WGEN2:FUNCtion:RAMP:SYMMetry                         #1222  SET 41320768  GET 413207A8  P0_42B1EC44
WGEN2:FUNCtion:SQUare:DCYCle                         #1220  SET 41320670  GET 413206B0  P0_42B1EC44
WGEN2:MODulation:AM:DEPTh                            #1250  SET 41320F94  GET 41320FD4  P0_42B1EC44
WGEN2:MODulation:AM:FREQuency                        #1249  SET 41320F18  GET 41320F58  P1_Float64
WGEN2:MODulation:FM:DEViation                        #1252  SET 4132108C  GET 413210CC  P1_Float64
WGEN2:MODulation:FM:FREQuency                        #1251  SET 41321010  GET 41321050  P1_Float64
WGEN2:MODulation:FSKey:FREQuency                     #1253  SET 41321108  GET 41321148  P1_Float64
WGEN2:MODulation:FSKey:RATE                          #1254  SET 41321184  GET 413211C4  P1_Float64
WGEN2:MODulation:FUNCtion                            #1247  SET 41320E20  GET 41320E60  P0_42B1A9AC
WGEN2:MODulation:FUNCtion:RAMP:SYMMetry              #1248  SET 41320E9C  GET 41320EDC  P0_42B1EC44
WGEN2:MODulation:NOISe                               #1244  SET 41320CAC  GET 41320CEC  P0_42B1EC44
WGEN2:MODulation:STATe                               #1245  SET 41320D28  GET 41320D68  P1_BoolNrf
WGEN2:MODulation:TYPE                                #1246  SET 41320DA4  GET 41320DE4  P0_42B1A928
WGEN2:OUTPut                                         #1214  SET 413203F8  GET 41320408  P1_BoolNrf
WGEN2:OUTPut:LOAD                                    #1215  SET 41320448  GET 41320488  P0_42B1A958
WGEN2:OUTPut:MODE                                    #1217  SET 41320540  GET 41320580  P0_42B1A8FC
WGEN2:OUTPut:POLarity                                #1216  SET 413204C4  GET 41320504  P0_42B1A908
WGEN2:OUTPut:SINGle                                  #1218  SET 413205BC
WGEN2:PERiod                                         #1224  SET 41320830  GET 4132087C  P0_42B1EC44
WGEN2:RST                                            #1213  SET 413203F0
WGEN2:TRACk                                          #1239  SET 41320BF4  GET 41320C04  P1_BoolNrf
WGEN2:TRACk:AMPLitude                                #1241  SET 41320C34  GET 41320C44  P1_BoolNrf
WGEN2:TRACk:CSIGnal                                  #1242  SET 41320C54
WGEN2:TRACk:FREQuency                                #1240  SET 41320C14  GET 41320C24  P1_BoolNrf
WGEN2:TRACk:PHASe                                    #1243  SET 41320C5C  GET 41320C6C  P0_42B1EC44
WGEN2:VOLTage                                        #1225  SET 413208B8  GET 413208F8  P1_Float64
WGEN2:VOLTage:HIGH                                   #1227  SET 41320980  GET 41320994  P1_Float64
WGEN2:VOLTage:LOW                                    #1228  SET 413209A4  GET 413209B8  P1_Float64
WGEN2:VOLTage:OFFSet                                 #1226  SET 41320934  GET 41320974  P1_Float64
WGEN:ARBitrary:BYTeorder                             #1229  SET 413209C8  GET 413209D4  P0_42B1A940
WGEN:ARBitrary:DATA                                  #1235  SET 41320AEC                P2_Float32
WGEN:ARBitrary:DATA:ATTRibute:POINts                 #1232                GET 41320AA4
WGEN:ARBitrary:DATA:CLEar                            #1233  SET 41320AE0
WGEN:ARBitrary:DATA:DAC                              #1236  SET 41320AF4                P2_Int16
WGEN:ARBitrary:DATA:FOO                              #1234  SET 41320AE8                P2_Int16
WGEN:ARBitrary:DATA:POINt                            #1237  SET 41320B2C  GET 41320B6C  P0_42B1EC44
WGEN:ARBitrary:DATA:VOLTage                          #1238  SET 41320BA8  GET 41320BE8  P1_Float64
WGEN:ARBitrary:INTerpolate                           #1230  SET 41320A10  GET 41320A50  P1_BoolNrf
WGEN:ARBitrary:STORe                                 #1231  SET 41320A5C                P0_42B1A8F4
WGEN:FREQuency                                       #1223  SET 413207E4  GET 41320824  P1_Float64
WGEN:FUNCtion                                        #1219  SET 413205F4  GET 41320634  P0_42B1A9AC
WGEN:FUNCtion:PULSe:WIDTh                            #1221  SET 413206EC  GET 4132072C  P1_Float64
WGEN:FUNCtion:RAMP:SYMMetry                          #1222  SET 41320768  GET 413207A8  P0_42B1EC44
WGEN:FUNCtion:SQUare:DCYCle                          #1220  SET 41320670  GET 413206B0  P0_42B1EC44
WGEN:MODulation:AM:DEPTh                             #1250  SET 41320F94  GET 41320FD4  P0_42B1EC44
WGEN:MODulation:AM:FREQuency                         #1249  SET 41320F18  GET 41320F58  P1_Float64
WGEN:MODulation:FM:DEViation                         #1252  SET 4132108C  GET 413210CC  P1_Float64
WGEN:MODulation:FM:FREQuency                         #1251  SET 41321010  GET 41321050  P1_Float64
WGEN:MODulation:FSKey:FREQuency                      #1253  SET 41321108  GET 41321148  P1_Float64
WGEN:MODulation:FSKey:RATE                           #1254  SET 41321184  GET 413211C4  P1_Float64
WGEN:MODulation:FUNCtion                             #1247  SET 41320E20  GET 41320E60  P0_42B1A9AC
WGEN:MODulation:FUNCtion:RAMP:SYMMetry               #1248  SET 41320E9C  GET 41320EDC  P0_42B1EC44
WGEN:MODulation:NOISe                                #1244  SET 41320CAC  GET 41320CEC  P0_42B1EC44
WGEN:MODulation:STATe                                #1245  SET 41320D28  GET 41320D68  P1_BoolNrf
WGEN:MODulation:TYPE                                 #1246  SET 41320DA4  GET 41320DE4  P0_42B1A928
WGEN:OUTPut                                          #1214  SET 413203F8  GET 41320408  P1_BoolNrf
WGEN:OUTPut:LOAD                                     #1215  SET 41320448  GET 41320488  P0_42B1A958
WGEN:OUTPut:MODE                                     #1217  SET 41320540  GET 41320580  P0_42B1A8FC
WGEN:OUTPut:POLarity                                 #1216  SET 413204C4  GET 41320504  P0_42B1A908
WGEN:OUTPut:SINGle                                   #1218  SET 413205BC
WGEN:PERiod                                          #1224  SET 41320830  GET 4132087C  P0_42B1EC44
WGEN:RST                                             #1213  SET 413203F0
WGEN:TRACk                                           #1239  SET 41320BF4  GET 41320C04  P1_BoolNrf
WGEN:TRACk:AMPLitude                                 #1241  SET 41320C34  GET 41320C44  P1_BoolNrf
WGEN:TRACk:CSIGnal                                   #1242  SET 41320C54
WGEN:TRACk:FREQuency                                 #1240  SET 41320C14  GET 41320C24  P1_BoolNrf
WGEN:TRACk:PHASe                                     #1243  SET 41320C5C  GET 41320C6C  P0_42B1EC44
WGEN:VOLTage                                         #1225  SET 413208B8  GET 413208F8  P1_Float64
WGEN:VOLTage:HIGH                                    #1227  SET 41320980  GET 41320994  P1_Float64
WGEN:VOLTage:LOW                                     #1228  SET 413209A4  GET 413209B8  P1_Float64
WGEN:VOLTage:OFFSet                                  #1226  SET 41320934  GET 41320974  P1_Float64
WMEM1:CLEar                                          #1262  SET 413212BC
WMEM1:COMPare                                        #1263                GET 413212CC
WMEM1:DISPlay                                        #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEM1:LABel                                          #1261  SET 4132129C  GET 413212AC  P1_String
WMEM1:SAVE                                           #1260  SET 4132128C                P0_42B1A7DC
WMEM1:SKEW                                           #1259  SET 41321268  GET 41321278  P1_Float64
WMEM1:YOFFset                                        #1257  SET 41321220  GET 41321230  P1_Float64
WMEM1:YRANge                                         #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEM1:YSCale                                         #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEM2:CLEar                                          #1262  SET 413212BC
WMEM2:COMPare                                        #1263                GET 413212CC
WMEM2:DISPlay                                        #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEM2:LABel                                          #1261  SET 4132129C  GET 413212AC  P1_String
WMEM2:SAVE                                           #1260  SET 4132128C                P0_42B1A7DC
WMEM2:SKEW                                           #1259  SET 41321268  GET 41321278  P1_Float64
WMEM2:YOFFset                                        #1257  SET 41321220  GET 41321230  P1_Float64
WMEM2:YRANge                                         #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEM2:YSCale                                         #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEM3:CLEar                                          #1262  SET 413212BC
WMEM3:COMPare                                        #1263                GET 413212CC
WMEM3:DISPlay                                        #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEM3:LABel                                          #1261  SET 4132129C  GET 413212AC  P1_String
WMEM3:SAVE                                           #1260  SET 4132128C                P0_42B1A7DC
WMEM3:SKEW                                           #1259  SET 41321268  GET 41321278  P1_Float64
WMEM3:YOFFset                                        #1257  SET 41321220  GET 41321230  P1_Float64
WMEM3:YRANge                                         #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEM3:YSCale                                         #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEM4:CLEar                                          #1262  SET 413212BC
WMEM4:COMPare                                        #1263                GET 413212CC
WMEM4:DISPlay                                        #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEM4:LABel                                          #1261  SET 4132129C  GET 413212AC  P1_String
WMEM4:SAVE                                           #1260  SET 4132128C                P0_42B1A7DC
WMEM4:SKEW                                           #1259  SET 41321268  GET 41321278  P1_Float64
WMEM4:YOFFset                                        #1257  SET 41321220  GET 41321230  P1_Float64
WMEM4:YRANge                                         #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEM4:YSCale                                         #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEMORY1:CLEar                                       #1262  SET 413212BC
WMEMORY1:COMPare                                     #1263                GET 413212CC
WMEMORY1:DISPlay                                     #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEMORY1:LABel                                       #1261  SET 4132129C  GET 413212AC  P1_String
WMEMORY1:SAVE                                        #1260  SET 4132128C                P0_42B1A7DC
WMEMORY1:SKEW                                        #1259  SET 41321268  GET 41321278  P1_Float64
WMEMORY1:YOFFset                                     #1257  SET 41321220  GET 41321230  P1_Float64
WMEMORY1:YRANge                                      #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEMORY1:YSCale                                      #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEMORY2:CLEar                                       #1262  SET 413212BC
WMEMORY2:COMPare                                     #1263                GET 413212CC
WMEMORY2:DISPlay                                     #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEMORY2:LABel                                       #1261  SET 4132129C  GET 413212AC  P1_String
WMEMORY2:SAVE                                        #1260  SET 4132128C                P0_42B1A7DC
WMEMORY2:SKEW                                        #1259  SET 41321268  GET 41321278  P1_Float64
WMEMORY2:YOFFset                                     #1257  SET 41321220  GET 41321230  P1_Float64
WMEMORY2:YRANge                                      #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEMORY2:YSCale                                      #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEMORY3:CLEar                                       #1262  SET 413212BC
WMEMORY3:COMPare                                     #1263                GET 413212CC
WMEMORY3:DISPlay                                     #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEMORY3:LABel                                       #1261  SET 4132129C  GET 413212AC  P1_String
WMEMORY3:SAVE                                        #1260  SET 4132128C                P0_42B1A7DC
WMEMORY3:SKEW                                        #1259  SET 41321268  GET 41321278  P1_Float64
WMEMORY3:YOFFset                                     #1257  SET 41321220  GET 41321230  P1_Float64
WMEMORY3:YRANge                                      #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEMORY3:YSCale                                      #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
WMEMORY4:CLEar                                       #1262  SET 413212BC
WMEMORY4:COMPare                                     #1263                GET 413212CC
WMEMORY4:DISPlay                                     #1258  SET 41321244  GET 41321254  P1_BoolNrf
WMEMORY4:LABel                                       #1261  SET 4132129C  GET 413212AC  P1_String
WMEMORY4:SAVE                                        #1260  SET 4132128C                P0_42B1A7DC
WMEMORY4:SKEW                                        #1259  SET 41321268  GET 41321278  P1_Float64
WMEMORY4:YOFFset                                     #1257  SET 41321220  GET 41321230  P1_Float64
WMEMORY4:YRANge                                      #1256  SET 413211F8  GET 4132120C  P0_42B1EC44
WMEMORY4:YSCale                                      #1255  SET 413211D0  GET 413211E4  P0_42B1EC44
ZOOm:HORizontal:POSition                             #1060  SET 4131F568  GET 4131F578  P0_42B1EC44
ZOOm:HORizontal:SCAle                                #0918  SET 4131D720  GET 4131D730  P0_42B1EC44
ZOOm:STATE                                           #1061  SET 4131F584  GET 4131F590  P1_BoolNrf
_TRG                                                 #0013  SET 4130FED4
```

```
42B19CD8     1 - INFInite
42B19CD8     0 - AUTO
42B19CD8     0 - MINImum
-----------------------------------
42B19CF8     0 - HIGH
42B19CF8     1 - MEDium
42B19CF8     2 - LOW
-----------------------------------
42B19D10     0 - TRACk
42B19D10     1 - INDependent
-----------------------------------
42B19D28     3 - CURSOR1
42B19D28     4 - CURSOR2
-----------------------------------
42B19D58     0 - OFF
42B19D58     1 - HBArs
42B19D58     2 - WAVEform
42B19D58     3 - VBArs
42B19D58     4 - GRATicule
42B19D58     5 - OTHER
-----------------------------------
42B19D84     0 - ASCIi
42B19D84     1 - RIBinary
42B19D84     2 - RPBinary
42B19D84     3 - SRIbinary
42B19D84     4 - SRPbinary
-----------------------------------
42B19D9C     3 - ENV
42B19D9C     0 - Y
-----------------------------------
42B19DB4     4 - ASCII
42B19DB4     6 - BIN
-----------------------------------
42B19DCC     1 - MSB
42B19DCC     0 - LSB
-----------------------------------
42B19DE4     0 - RI
42B19DE4     1 - RP
-----------------------------------
42B19DFC     0 - DB
42B19DFC     1 - LINEAR
-----------------------------------
42B19E28     0 - ADVanced
42B19E28     1 - DPO
42B19E28     2 - DUAL
42B19E28     3 - FFT
42B19E28     4 - OTHER
-----------------------------------
42B19E54     3 - BLAckmanharris
42B19E54     1 - HAMming
42B19E54     2 - HANning
42B19E54     0 - RECTangular
42B19E54     5 - OTHER
-----------------------------------
42B19E6C     0 - FIFty
42B19E6C     1 - MEG
-----------------------------------
42B19E84    12 - A
42B19E84     1 - V
-----------------------------------
42B19EA4     2 - AC
42B19EA4     1 - DC
42B19EA4     0 - GND
-----------------------------------
42B19ED4    20 - TWEnty
42B19ED4   100 - HUNdred
42B19ED4   150 - ONEFifty
42B19ED4   500 - FULl
42B19ED4    20 - ON
42B19ED4   500 - OFF
-----------------------------------
42B19EF4     1 - HIGH
42B19EF4     0 - LOW
42B19EF4     6 - OTHER
-----------------------------------
42B19F0C     1 - PATtern
42B19F0C     0 - STATE
-----------------------------------
42B19F38     0 - AND
42B19F38     1 - NANd
42B19F38     2 - NOR
42B19F38     3 - OR
42B19F38     4 - OTHER
-----------------------------------
42B19F74     0 - ODD
42B19F74     1 - EVEN
42B19F74     2 - ALLFields
42B19F74     3 - ALLLines
42B19F74     0 - FIELD1
42B19F74     1 - FIELD2
42B19F74     7 - NUMERic
42B19F74     8 - OTHER
-----------------------------------
42B19FA4     0 - NTSc
42B19FA4     1 - PAL
42B19FA4     2 - SECAM
42B19FA4     3 - CUSTom
42B19FA4     4 - HDTV
42B19FA4     5 - OTHER
-----------------------------------
42B19FE0     0 - HD1080I50
42B19FE0     1 - HD1080I60
42B19FE0     2 - HD1080P24
42B19FE0     3 - HD1080P25
42B19FE0     4 - HD1080SF24
42B19FE0     5 - HD480P60
42B19FE0     6 - HD720P60
42B19FE0     7 - OTHER
-----------------------------------
42B1A00C     3 - SLOWERthan
42B1A00C     4 - FASTERThan
42B1A00C     5 - EQual
42B1A00C     6 - NOTEQual
42B1A00C     7 - OTHER
-----------------------------------
42B1A048     0 - OCCurs
42B1A048     1 - TRUe
42B1A048     2 - FALSe
42B1A048     3 - LESSThan
42B1A048     4 - MOREThan
42B1A048     5 - EQual
42B1A048     6 - NOTEQual
42B1A048     7 - OTHER
-----------------------------------
42B1A060     0 - TTL
42B1A060     1 - ECL
-----------------------------------
42B1A080     3 - EITher
42B1A080     1 - POSITIVe
42B1A080     0 - NEGAtive
-----------------------------------
42B1A0A0     0 - WIDth
42B1A0A0     1 - RUNT
42B1A0A0     2 - SLEWRate
-----------------------------------
42B1A0D0     0 - EDGe
42B1A0D0     1 - VIDeo
42B1A0D0     2 - COMMunication
42B1A0D0     3 - LOGIc
42B1A0D0     4 - PULse
42B1A0D0     5 - OTHER
-----------------------------------
42B1A0E8     1 - AUTO
42B1A0E8     0 - NORMal
-----------------------------------
42B1A100     0 - ECL
42B1A100     1 - TTL
-----------------------------------
42B1A148     0 - CH1
42B1A148     1 - CH2
42B1A148     2 - CH3
42B1A148     3 - CH4
42B1A148     5 - EXT
42B1A148     6 - EXT10
42B1A148     7 - VERTical
42B1A148     4 - LINE
42B1A148     8 - ALTernating
42B1A148     9 - OTHER
-----------------------------------
42B1A168     1 - RISe
42B1A168     0 - FALL
42B1A168     4 - OTHER
-----------------------------------
42B1A194     0 - AC
42B1A194     1 - DC
42B1A194     2 - HFRej
42B1A194     3 - LFRej
42B1A194     4 - NOISErej
-----------------------------------
42B1A1B4     0 - INFiniivision
42B1A1B4     1 - TDS3K
42B1A1B4     0 - STANdard
-----------------------------------
42B1A1E0     0 - OFF
42B1A1E0     1 - MEAS1
42B1A1E0     2 - MEAS2
42B1A1E0     3 - MEAS3
42B1A1E0     4 - MEAS4
-----------------------------------
42B1A1F4     0 - ABSolute
42B1A1F4     1 - PERCent
-----------------------------------
42B1A2B0    15 - AMPlitude
42B1A2B0    22 - AREa
42B1A2B0    47 - BURst
42B1A2B0    21 - CARea
42B1A2B0    18 - CMEan
42B1A2B0    24 - CRMs
42B1A2B0    38 - DELay
42B1A2B0    31 - FALL
42B1A2B0     0 - FREQuency
42B1A2B0    12 - HIGH
42B1A2B0    13 - LOW
42B1A2B0    11 - MAXimum
42B1A2B0    19 - MEAN
42B1A2B0    14 - MINI
42B1A2B0    14 - MINimum
42B1A2B0     6 - NDUty
42B1A2B0    33 - NOVershoot
42B1A2B0     3 - NWIdth
42B1A2B0     5 - PDUT
42B1A2B0     5 - PDUty
42B1A2B0     1 - PERIod
42B1A2B0    39 - PHAse
42B1A2B0    16 - PK2pk
42B1A2B0    32 - POVershoot
42B1A2B0     2 - PWIdth
42B1A2B0    30 - RISe
42B1A2B0    25 - RMS
-----------------------------------
42B1A2BC     1 - RISe
42B1A2BC     0 - FALL
-----------------------------------
42B1A2D0     0 - FORWards
42B1A2D0     1 - BACKWards
-----------------------------------
42B1A2E8     0 - LOW
42B1A2E8     1 - HIGH
-----------------------------------
42B1A314     0 - EXECute
42B1A314     1 - UNDO
42B1A314     2 - VIDeo
42B1A314     3 - VFields
42B1A314     4 - VLines
-----------------------------------
42B1A338     0 - OFF
42B1A338     0 - STOP
42B1A338     1 - ON
42B1A338     1 - RUN
-----------------------------------
42B1A350     1 - RUNSTop
42B1A350     2 - SEQuence
-----------------------------------
42B1A37C     0 - SAMple
42B1A37C     1 - PEAKdetect
42B1A37C     2 - AVErage
42B1A37C     3 - ENVelope
42B1A37C     4 - OTHER
-----------------------------------
42B1A390     0 - INFInite
-----------------------------------
42B1A3FC     1 - ENGLish
42B1A3FC     2 - ENGLish
42B1A3FC     3 - ENGLish
42B1A3FC     5 - FRENch
42B1A3FC     4 - GERMan
42B1A3FC     8 - ITALian
42B1A3FC    15 - PORTUguese
42B1A3FC     6 - SPANish
42B1A3FC     7 - SPANish
42B1A3FC    16 - RUSSian
42B1A3FC    11 - JAPAnese
42B1A3FC    12 - KOREan
42B1A3FC    13 - TRADitionalchinese
42B1A3FC    14 - TRADitionalchinese
42B1A3FC     9 - SIMPlifiedchinese
42B1A3FC    10 - SIMPlifiedchinese
-----------------------------------
42B1A450     0 - CH1
42B1A450     1 - CH2
42B1A450     2 - CH3
42B1A450     3 - CH4
42B1A450    36 - REF1
42B1A450    37 - REF2
42B1A450    38 - REF3
42B1A450    39 - REF4
42B1A450    26 - MATH
42B1A450    26 - MATH1
42B1A450    26 - MATH2
42B1A450    26 - MATH3
-----------------------------------
42B1A468     1 - ON
42B1A468     0 - OFF
-----------------------------------
42B1A480     1 - DC
42B1A480     0 - AC
-----------------------------------
42B1A4A4     0 - DCDC
42B1A4A4     1 - DCAC
42B1A4A4     2 - ACDC
42B1A4A4     3 - ACAC
-----------------------------------
42B1A4C4     0 - WAVeform
42B1A4C4     1 - RDS
42B1A4C4     2 - VCE
-----------------------------------
42B1A4F4    49 - FACTor
42B1A4F4    50 - REAL
42B1A4F4    51 - APParent
42B1A4F4    52 - REACtive
42B1A4F4    53 - CRESt
42B1A4F4    54 - ANGLe
-----------------------------------
42B1A53C     1 - PERiod
42B1A53C     0 - FREQuency
42B1A53C     2 - PWIDth
42B1A53C     3 - NWIDth
42B1A53C     5 - DUTYcycle
42B1A53C    42 - VRATio
42B1A53C    20 - VAVerage
42B1A53C    29 - ACRMs
42B1A53C    30 - RISetime
42B1A53C    31 - FALLtime
-----------------------------------
42B1A554     0 - V
42B1A554     1 - I
-----------------------------------
42B1A594     2 - TABLe
42B1A594     1 - BAR
42B1A594     0 - OFF
-----------------------------------
42B1A5AC     0 - MEASured
42B1A5AC     1 - USER
-----------------------------------
42B1A5D0     0 - A
42B1A5D0     1 - B
42B1A5D0     2 - C
42B1A5D0     3 - D
-----------------------------------
42B1A5F4     0 - F50
42B1A5F4     1 - F60
42B1A5F4     2 - F400
42B1A5F4     3 - AUTO
-----------------------------------
42B1A654     0 - HARMonics
42B1A654    15 - DESKew
42B1A654     1 - EFFiciency
42B1A654     4 - RIPPle
42B1A654     5 - MODulation
42B1A654     6 - QUALity
42B1A654     9 - SLEW
42B1A654    11 - RDSVce
42B1A654    12 - SWITch
42B1A654     3 - INRush
42B1A654    13 - TRANsient
42B1A654    14 - ONOFf
42B1A654     7 - PSRR
42B1A654     8 - CLResponse
-----------------------------------
42B1A6C8     0 - CHAN1
42B1A6C8     0 - CHANNEL1
42B1A6C8     0 - ANAL1
42B1A6C8     0 - ANALOG1
42B1A6C8     1 - CHAN2
42B1A6C8     1 - CHANNEL2
42B1A6C8     1 - ANAL2
42B1A6C8     1 - ANALOG2
42B1A6C8     2 - CHAN3
42B1A6C8     2 - CHANNEL3
42B1A6C8     2 - ANAL3
42B1A6C8     2 - ANALOG3
42B1A6C8     3 - CHAN4
42B1A6C8     3 - CHANNEL4
42B1A6C8     3 - ANAL4
42B1A6C8     3 - ANALOG4
42B1A6C8 65535 - NONE
-----------------------------------
42B1A7DC     0 - CHAN1
42B1A7DC     0 - CHANNEL1
42B1A7DC     0 - ANAL1
42B1A7DC     0 - ANALOG1
42B1A7DC     1 - CHAN2
42B1A7DC     1 - CHANNEL2
42B1A7DC     1 - ANAL2
42B1A7DC     1 - ANALOG2
42B1A7DC     2 - CHAN3
42B1A7DC     2 - CHANNEL3
42B1A7DC     2 - ANAL3
42B1A7DC     2 - ANALOG3
42B1A7DC     3 - CHAN4
42B1A7DC     3 - CHANNEL4
42B1A7DC     3 - ANAL4
42B1A7DC     3 - ANALOG4
42B1A7DC    26 - FUNC1
42B1A7DC    26 - FUNCTION1
42B1A7DC    26 - MATH1
42B1A7DC    27 - FUNC2
42B1A7DC    27 - FUNCTION2
42B1A7DC    27 - MATH2
42B1A7DC    28 - FUNC3
42B1A7DC    28 - FUNCTION3
42B1A7DC    28 - MATH3
42B1A7DC    57 - FFT
42B1A7DC    57 - FFT1
42B1A7DC    29 - FUNC4
42B1A7DC    29 - FUNCTION4
42B1A7DC    29 - MATH4
42B1A7DC    27 - FUNC
42B1A7DC    27 - FUNCTION
42B1A7DC    27 - MATH
42B1A7DC    36 - WMEM1
42B1A7DC    36 - WMEMORY1
42B1A7DC    37 - WMEM2
42B1A7DC    37 - WMEMORY2
42B1A7DC    38 - WMEM3
42B1A7DC    38 - WMEMORY3
42B1A7DC    39 - WMEM4
42B1A7DC    39 - WMEMORY4
42B1A7DC 65535 - NONE
-----------------------------------
42B1A8F4     0 - CHAN1
42B1A8F4     0 - CHANNEL1
42B1A8F4     0 - ANAL1
42B1A8F4     0 - ANALOG1
42B1A8F4     1 - CHAN2
42B1A8F4     1 - CHANNEL2
42B1A8F4     1 - ANAL2
42B1A8F4     1 - ANALOG2
42B1A8F4     2 - CHAN3
42B1A8F4     2 - CHANNEL3
42B1A8F4     2 - ANAL3
42B1A8F4     2 - ANALOG3
42B1A8F4     3 - CHAN4
42B1A8F4     3 - CHANNEL4
42B1A8F4     3 - ANAL4
42B1A8F4     3 - ANALOG4
42B1A8F4    36 - WMEM1
42B1A8F4    36 - WMEMORY1
42B1A8F4    37 - WMEM2
42B1A8F4    37 - WMEMORY2
42B1A8F4    38 - WMEM3
42B1A8F4    38 - WMEMORY3
42B1A8F4    39 - WMEM4
42B1A8F4    39 - WMEMORY4
42B1A8F4    26 - FUNC1
42B1A8F4    26 - FUNCTION1
42B1A8F4    26 - MATH1
42B1A8F4    27 - FUNC2
42B1A8F4    27 - FUNCTION2
42B1A8F4    27 - MATH2
42B1A8F4    28 - FUNC3
42B1A8F4    28 - FUNCTION3
42B1A8F4    28 - MATH3
42B1A8F4    57 - FFT
42B1A8F4    57 - FFT1
42B1A8F4    29 - FUNC4
42B1A8F4    29 - FUNCTION4
42B1A8F4    29 - MATH4
42B1A8F4    27 - FUNC
42B1A8F4    27 - FUNCTION
42B1A8F4    27 - MATH
42B1A8F4 65535 - NONE
-----------------------------------
42B1A8FC     0 - NORMal
42B1A8FC     1 - SINGle
-----------------------------------
42B1A908     0 - NORMal
42B1A908     1 - INVerted
-----------------------------------
42B1A928     0 - AM
42B1A928     1 - FM
42B1A928     2 - FSK
-----------------------------------
42B1A940     1 - MSBFirst
42B1A940     0 - LSBFirst
-----------------------------------
42B1A958     0 - ONEMeg
42B1A958     1 - FIFTy
-----------------------------------
42B1A9AC     0 - SINusoid
42B1A9AC     1 - SQUare
42B1A9AC     2 - RAMP
42B1A9AC     3 - PULSe
42B1A9AC     4 - DC
42B1A9AC     5 - NOISe
42B1A9AC     6 - SINC
42B1A9AC     7 - EXPRise
42B1A9AC     8 - EXPFall
42B1A9AC     9 - CARDiac
42B1A9AC    10 - GAUSsian
42B1A9AC    11 - ARBitrary
-----------------------------------
42B1AAF8     0 - SINusoid
42B1AAF8     2 - NOISy
42B1AAF8     3 - PHASe
42B1AAF8    20 - HARMonics
42B1AAF8    21 - COUPling
42B1AAF8     4 - RINGing
42B1AAF8     5 - SINGle
42B1AAF8    15 - FSK
42B1AAF8     7 - AM
42B1AAF8     8 - CLK
42B1AAF8     9 - GLITch
42B1AAF8    18 - BURSt
42B1AAF8    10 - MSO
42B1AAF8    11 - RUNT
42B1AAF8    12 - TRANsition
42B1AAF8    13 - RFBurst
42B1AAF8    14 - FMBurst
42B1AAF8    16 - SHOLd
42B1AAF8    17 - LFSine
42B1AAF8    19 - ETE
42B1AAF8    22 - NMONotonic
42B1AAF8    28 - CAN
42B1AAF8    29 - CFD
42B1AAF8    35 - LIN
42B1AAF8    40 - UART
42B1AAF8    33 - I2C
42B1AAF8    39 - SPI
42B1AAF8    34 - I2S
42B1AAF8    27 - ARINc
42B1AAF8    30 - CANLin
42B1AAF8    31 - CXPI
42B1AAF8    32 - FLEXray
42B1AAF8    36 - MIL
42B1AAF8    37 - MIL2
42B1AAF8    38 - MANChester
42B1AAF8    41 - USB
42B1AAF8    42 - USBPd
42B1AAF8    43 - SENT
42B1AAF8    23 - JITTer
42B1AAF8    24 - SJITter
42B1AAF8    26 - DCMotor
42B1AAF8    25 - NFC
42B1AAF8    57 - RTEYe
42B1AAF8    58 - KEYSight
-----------------------------------
42B1AB64     0 - CHAN1
42B1AB64     0 - CHANNEL1
42B1AB64     0 - ANAL1
42B1AB64     0 - ANALOG1
42B1AB64     1 - CHAN2
42B1AB64     1 - CHANNEL2
42B1AB64     1 - ANAL2
42B1AB64     1 - ANALOG2
42B1AB64     2 - CHAN3
42B1AB64     2 - CHANNEL3
42B1AB64     2 - ANAL3
42B1AB64     2 - ANALOG3
42B1AB64     3 - CHAN4
42B1AB64     3 - CHANNEL4
42B1AB64     3 - ANAL4
42B1AB64     3 - ANALOG4
-----------------------------------
42B1AB7C     0 - SUB0
42B1AB7C     1 - SUB1
42B1AB7C     0 - RX
42B1AB7C     1 - TX
42B1AB7C     0 - MOSI
42B1AB7C     1 - MISO
42B1AB7C     0 - FAST
42B1AB7C     1 - SLOW
-----------------------------------
42B1ACB8     0 - CHAN1
42B1ACB8     0 - CHANNEL1
42B1ACB8     0 - ANAL1
42B1ACB8     0 - ANALOG1
42B1ACB8     1 - CHAN2
42B1ACB8     1 - CHANNEL2
42B1ACB8     1 - ANAL2
42B1ACB8     1 - ANALOG2
42B1ACB8     2 - CHAN3
42B1ACB8     2 - CHANNEL3
42B1ACB8     2 - ANAL3
42B1ACB8     2 - ANALOG3
42B1ACB8     3 - CHAN4
42B1ACB8     3 - CHANNEL4
42B1ACB8     3 - ANAL4
42B1ACB8     3 - ANALOG4
42B1ACB8    26 - FUNC1
42B1ACB8    26 - FUNCTION1
42B1ACB8    26 - MATH1
42B1ACB8    27 - FUNC2
42B1ACB8    27 - FUNCTION2
42B1ACB8    27 - MATH2
42B1ACB8    28 - FUNC3
42B1ACB8    28 - FUNCTION3
42B1ACB8    28 - MATH3
42B1ACB8    57 - FFT
42B1ACB8    57 - FFT1
42B1ACB8    29 - FUNC4
42B1ACB8    29 - FUNCTION4
42B1ACB8    29 - MATH4
42B1ACB8    27 - FUNC
42B1ACB8    27 - FUNCTION
42B1ACB8    27 - MATH
42B1ACB8    36 - WMEM1
42B1ACB8    36 - WMEMORY1
42B1ACB8    37 - WMEM2
42B1ACB8    37 - WMEMORY2
42B1ACB8    38 - WMEM3
42B1ACB8    38 - WMEMORY3
42B1ACB8    39 - WMEM4
42B1ACB8    39 - WMEMORY4
42B1ACB8    30 - BUS1
42B1ACB8    31 - BUS2
42B1ACB8    32 - SBUS1
42B1ACB8    32 - SBUS
42B1ACB8    33 - SBUS2
42B1ACB8    10 - POD1
42B1ACB8    18 - POD2
-----------------------------------
42B1ACC8     0 - NORMal
42B1ACC8     1 - MAXimum
42B1ACC8     1 - ALL
42B1ACC8     2 - RAW
-----------------------------------
42B1ACD0     1 - MSBFirst
42B1ACD0     0 - LSBFirst
-----------------------------------
42B1ACD8     0 - MAIN
42B1ACD8     0 - NORMal
-----------------------------------
42B1ACFC     0 - BYTE
42B1ACFC     1 - WORD
42B1ACFC     4 - ASCii
42B1ACFC     5 - ASCii
-----------------------------------
42B1AD88     0 - CHAN1
42B1AD88     0 - CHANNEL1
42B1AD88     0 - ANAL1
42B1AD88     0 - ANALOG1
42B1AD88     1 - CHAN2
42B1AD88     1 - CHANNEL2
42B1AD88     1 - ANAL2
42B1AD88     1 - ANALOG2
42B1AD88     2 - CHAN3
42B1AD88     2 - CHANNEL3
42B1AD88     2 - ANAL3
42B1AD88     2 - ANALOG3
42B1AD88     3 - CHAN4
42B1AD88     3 - CHANNEL4
42B1AD88     3 - ANAL4
42B1AD88     3 - ANALOG4
42B1AD88    45 - POD1
42B1AD88    45 - LCHAN0_7
42B1AD88    46 - POD2
42B1AD88    46 - LCHAN8_15
42B1AD88 65535 - NONE
-----------------------------------
42B1AF1C     0 - CHAN1
42B1AF1C     0 - CHANNEL1
42B1AF1C     0 - ANAL1
42B1AF1C     0 - ANALOG1
42B1AF1C     1 - CHAN2
42B1AF1C     1 - CHANNEL2
42B1AF1C     1 - ANAL2
42B1AF1C     1 - ANALOG2
42B1AF1C     2 - CHAN3
42B1AF1C     2 - CHANNEL3
42B1AF1C     2 - ANAL3
42B1AF1C     2 - ANALOG3
42B1AF1C     3 - CHAN4
42B1AF1C     3 - CHANNEL4
42B1AF1C     3 - ANAL4
42B1AF1C     3 - ANALOG4
42B1AF1C    10 - DIG0
42B1AF1C    10 - DIGITAL0
42B1AF1C    11 - DIG1
42B1AF1C    11 - DIGITAL1
42B1AF1C    12 - DIG2
42B1AF1C    12 - DIGITAL2
42B1AF1C    13 - DIG3
42B1AF1C    13 - DIGITAL3
42B1AF1C    14 - DIG4
42B1AF1C    14 - DIGITAL4
42B1AF1C    15 - DIG5
42B1AF1C    15 - DIGITAL5
42B1AF1C    16 - DIG6
42B1AF1C    16 - DIGITAL6
42B1AF1C    17 - DIG7
42B1AF1C    17 - DIGITAL7
42B1AF1C    18 - DIG8
42B1AF1C    18 - DIGITAL8
42B1AF1C    19 - DIG9
42B1AF1C    19 - DIGITAL9
42B1AF1C    20 - DIG10
42B1AF1C    20 - DIGITAL10
42B1AF1C    21 - DIG11
42B1AF1C    21 - DIGITAL11
42B1AF1C    22 - DIG12
42B1AF1C    22 - DIGITAL12
42B1AF1C    23 - DIG13
42B1AF1C    23 - DIGITAL13
42B1AF1C    24 - DIG14
42B1AF1C    24 - DIGITAL14
42B1AF1C    25 - DIG15
42B1AF1C    25 - DIGITAL15
42B1AF1C     4 - EXTernal
42B1AF1C 65535 - NONE
-----------------------------------
42B1AF3C     0 - OFF
42B1AF3C     1 - LFReject
42B1AF3C     1 - LF
42B1AF3C     2 - HFReject
42B1AF3C     2 - HF
-----------------------------------
42B1AFB0     0 - NONE
42B1AFB0     1 - EDGE
42B1AFB0     2 - GLITch
42B1AFB0     3 - PATTern
42B1AFB0     4 - TV
42B1AFB0     5 - EBURst
42B1AFB0     6 - TRANsition
42B1AFB0     7 - RUNT
42B1AFB0     8 - SHOLd
42B1AFB0     9 - SEQuence
42B1AFB0    10 - NONE
42B1AFB0    11 - USB
42B1AFB0    16 - OR
42B1AFB0    18 - NFC
42B1AFB0    17 - DELay
42B1AFB0    12 - SBUS1
42B1AFB0    13 - SBUS2
42B1AFB0    14 - SBUS3
42B1AFB0    15 - SBUS4
42B1AFB0    20 - PXISlave
42B1AFB0    22 - AUTO
-----------------------------------
42B1B10C     0 - CHAN1
42B1B10C     0 - CHANNEL1
42B1B10C     0 - ANAL1
42B1B10C     0 - ANALOG1
42B1B10C     1 - CHAN2
42B1B10C     1 - CHANNEL2
42B1B10C     1 - ANAL2
42B1B10C     1 - ANALOG2
42B1B10C     2 - CHAN3
42B1B10C     2 - CHANNEL3
42B1B10C     2 - ANAL3
42B1B10C     2 - ANALOG3
42B1B10C     3 - CHAN4
42B1B10C     3 - CHANNEL4
42B1B10C     3 - ANAL4
42B1B10C     3 - ANALOG4
42B1B10C    10 - DIG0
42B1B10C    10 - DIGITAL0
42B1B10C    11 - DIG1
42B1B10C    11 - DIGITAL1
42B1B10C    12 - DIG2
42B1B10C    12 - DIGITAL2
42B1B10C    13 - DIG3
42B1B10C    13 - DIGITAL3
42B1B10C    14 - DIG4
42B1B10C    14 - DIGITAL4
42B1B10C    15 - DIG5
42B1B10C    15 - DIGITAL5
42B1B10C    16 - DIG6
42B1B10C    16 - DIGITAL6
42B1B10C    17 - DIG7
42B1B10C    17 - DIGITAL7
42B1B10C    18 - DIG8
42B1B10C    18 - DIGITAL8
42B1B10C    19 - DIG9
42B1B10C    19 - DIGITAL9
42B1B10C    20 - DIG10
42B1B10C    20 - DIGITAL10
42B1B10C    21 - DIG11
42B1B10C    21 - DIGITAL11
42B1B10C    22 - DIG12
42B1B10C    22 - DIGITAL12
42B1B10C    23 - DIG13
42B1B10C    23 - DIGITAL13
42B1B10C    24 - DIG14
42B1B10C    24 - DIGITAL14
42B1B10C    25 - DIG15
42B1B10C    25 - DIGITAL15
42B1B10C     4 - EXTernal
42B1B10C     6 - LINE
42B1B10C 65535 - NONE
42B1B10C    46 - CMOS
42B1B10C    47 - ECL
42B1B10C    45 - TTL
-----------------------------------
42B1B288     0 - CHAN1
42B1B288     0 - CHANNEL1
42B1B288     0 - ANAL1
42B1B288     0 - ANALOG1
42B1B288     1 - CHAN2
42B1B288     1 - CHANNEL2
42B1B288     1 - ANAL2
42B1B288     1 - ANALOG2
42B1B288     2 - CHAN3
42B1B288     2 - CHANNEL3
42B1B288     2 - ANAL3
42B1B288     2 - ANALOG3
42B1B288     3 - CHAN4
42B1B288     3 - CHANNEL4
42B1B288     3 - ANAL4
42B1B288     3 - ANALOG4
42B1B288    10 - DIG0
42B1B288    10 - DIGITAL0
42B1B288    11 - DIG1
42B1B288    11 - DIGITAL1
42B1B288    12 - DIG2
42B1B288    12 - DIGITAL2
42B1B288    13 - DIG3
42B1B288    13 - DIGITAL3
42B1B288    14 - DIG4
42B1B288    14 - DIGITAL4
42B1B288    15 - DIG5
42B1B288    15 - DIGITAL5
42B1B288    16 - DIG6
42B1B288    16 - DIGITAL6
42B1B288    17 - DIG7
42B1B288    17 - DIGITAL7
42B1B288    18 - DIG8
42B1B288    18 - DIGITAL8
42B1B288    19 - DIG9
42B1B288    19 - DIGITAL9
42B1B288    20 - DIG10
42B1B288    20 - DIGITAL10
42B1B288    21 - DIG11
42B1B288    21 - DIGITAL11
42B1B288    22 - DIG12
42B1B288    22 - DIGITAL12
42B1B288    23 - DIG13
42B1B288    23 - DIGITAL13
42B1B288    24 - DIG14
42B1B288    24 - DIGITAL14
42B1B288    25 - DIG15
42B1B288    25 - DIGITAL15
42B1B288     4 - EXTernal
42B1B288     6 - LINE
42B1B288     7 - WGEN
42B1B288     7 - WGEN1
42B1B288     8 - WGEN2
42B1B288     9 - WMOD
42B1B288 65535 - NONE
-----------------------------------
42B1B2A8     0 - NORMal
42B1B2A8     1 - AUTO
42B1B2A8     0 - TRIGgered
-----------------------------------
42B1B2E0     1 - POSitive
42B1B2E0     1 - RISing
42B1B2E0     0 - NEGative
42B1B2E0     0 - FALLing
42B1B2E0     3 - EITHer
42B1B2E0     3 - BOTH
42B1B2E0     2 - ALTernate
-----------------------------------
42B1B2F0     1 - POSitive
42B1B2F0     1 - RISing
42B1B2F0     0 - NEGative
42B1B2F0     0 - FALLing
-----------------------------------
42B1B310     1 - DC
42B1B310     2 - AC
42B1B310     3 - LFReject
42B1B310     3 - LF
42B1B310     4 - TV
-----------------------------------
42B1B328     0 - NONE
42B1B328     1 - ASReq
42B1B328     2 - AALLreq
42B1B328     3 - AEITher
42B1B328     4 - BSReq
42B1B328     5 - BALLreq
42B1B328     6 - BEITher
42B1B328     7 - FSReq
-----------------------------------
42B1B384     0 - ATRigger
42B1B384     2 - ASReq
42B1B384     3 - AALLreq
42B1B384     4 - AEITher
42B1B384     5 - ASDDreq
42B1B384     5 - ASDDReq
42B1B384     6 - BSReq
42B1B384     7 - BALLreq
42B1B384     8 - BEITher
42B1B384     9 - BATTrib
42B1B384    10 - FSReq
42B1B384    11 - FAReq
42B1B384    12 - FPReamble
-----------------------------------
42B1B39C     0 - POLLer
42B1B39C     1 - LISTener
-----------------------------------
42B1B3CC     0 - A
42B1B3CC     0 - A106
42B1B3CC     1 - B
42B1B3CC     1 - B106
42B1B3CC     2 - F212
42B1B3CC     3 - F424
-----------------------------------
42B1B3E4    11 - LOW
42B1B3E4    12 - FULL
-----------------------------------
42B1B410     0 - SOP
42B1B410     1 - EOP
42B1B410     2 - RESet
42B1B410     3 - ENTersuspend
42B1B410     4 - EXITsuspend
-----------------------------------
42B1B484     0 - OFF
42B1B484     1 - PTR0
42B1B484     1 - PTRIG0
42B1B484     2 - PTR1
42B1B484     2 - PTRIG1
42B1B484     3 - PTR2
42B1B484     3 - PTRIG2
42B1B484     4 - PTR3
42B1B484     4 - PTRIG3
42B1B484     5 - PTR4
42B1B484     5 - PTRIG4
42B1B484     6 - PTR5
42B1B484     6 - PTRIG5
42B1B484     7 - PTR6
42B1B484     7 - PTRIG6
42B1B484     8 - PTR7
42B1B484     8 - PTRIG7
-----------------------------------
42B1B4A4     0 - OFF
42B1B4A4     2 - MASTer
42B1B4A4     1 - SLAVe
-----------------------------------
42B1B4DC     0 - INTersect
42B1B4DC     1 - NOTintersect
-----------------------------------
42B1B4F4     0 - HEX
42B1B4F4     2 - ASCii
-----------------------------------
42B1B580     3 - GENeric
42B1B580     0 - NTSC
42B1B580     1 - PAL
42B1B580     4 - PALM
42B1B580     2 - SECam
42B1B580     5 - P480L60HZ
42B1B580     5 - P480
42B1B580     6 - P567L50HZ
42B1B580     6 - P567
42B1B580     7 - P720L50HZ
42B1B580     8 - P720L60HZ
42B1B580     8 - P720
42B1B580     9 - P1080L24HZ
42B1B580     9 - P1080
42B1B580    10 - P1080L25HZ
42B1B580    11 - P1080L30HZ
42B1B580    12 - P1080L50HZ
42B1B580    13 - P1080L60HZ
42B1B580    14 - I1080L50HZ
42B1B580    14 - I1080
42B1B580    15 - I1080L60HZ
-----------------------------------
42B1B610     0 - FIE1
42B1B610     0 - FIELD1
42B1B610     0 - F1
42B1B610     1 - FIE2
42B1B610     1 - FIELD2
42B1B610     1 - F2
42B1B610     2 - AFIelds
42B1B610     2 - ALLFields
42B1B610     2 - ALLFLDS
42B1B610     3 - ALINes
42B1B610     3 - ALLLines
42B1B610     7 - LINE
42B1B610     4 - LFI1
42B1B610     4 - LFIELD1
42B1B610     4 - LINEF1
42B1B610     4 - LINEFIELD1
42B1B610     5 - LFI2
42B1B610     5 - LFIELD2
42B1B610     5 - LINEF2
42B1B610     5 - LINEFIELD2
42B1B610     6 - LALTernate
42B1B610     6 - LINEAlt
-----------------------------------
42B1B670     1 - PATT1
42B1B670     1 - PATTERN1
42B1B670     2 - PATT2
42B1B670     2 - PATTERN2
42B1B670     3 - EDGE1
42B1B670     4 - EDGE2
42B1B670     5 - TIMer
42B1B670     0 - NONE
-----------------------------------
42B1B6C8     2 - PATT2
42B1B6C8     2 - PATTERN2
42B1B6C8     4 - EDGE2
42B1B6C8     0 - NONE
42B1B6C8     6 - NREFind
-----------------------------------
42B1B6EC     1 - PATT1
42B1B6EC     1 - PATTERN1
42B1B6EC     3 - EDGE1
42B1B6EC     0 - NONE
-----------------------------------
42B1B718     0 - NONE
42B1B718     2 - GREaterthan
42B1B718     1 - LESSthan
42B1B718     3 - RANGe
42B1B718     3 - INRange
-----------------------------------
42B1B750     2 - GREaterthan
42B1B750     1 - LESSthan
42B1B750     4 - INRange
42B1B750     4 - RANGe
42B1B750     5 - OUTRange
42B1B750     3 - TIMeout
42B1B750     0 - ENTered
-----------------------------------
42B1B780     0 - MAIN
42B1B780     0 - NORMal
42B1B780     1 - WINDow
42B1B780     1 - DELayed
42B1B780     2 - ROLL
42B1B780     3 - XY
-----------------------------------
42B1B7A4     0 - LEFT
42B1B7A4     1 - CENTer
42B1B7A4     2 - RIGHt
42B1B7A4     3 - CUSTom
-----------------------------------
42B1B7BC     0 - LOCK
42B1B7BC     1 - UNLock
-----------------------------------
42B1B7DC     0 - FILE
42B1B7DC     1 - SCReen
42B1B7DC     2 - BOTH
-----------------------------------
42B1B7F4     0 - CREate
42B1B7F4     1 - APPend
-----------------------------------
42B1B814     0 - USER
42B1B814     1 - SERVice
42B1B814     2 - FACTory
-----------------------------------
42B1B82C     0 - GROund
42B1B82C     1 - CENTer
-----------------------------------
42B1B84C     1 - ALLSine
42B1B84C     2 - DEMSine
42B1B84C     0 - NORMal
-----------------------------------
42B1B87C     0 - MASK
42B1B87C     1 - MEASure
42B1B87C     2 - SEGMented
42B1B87C     3 - LISTer
42B1B87C     4 - POWer
42B1B87C     5 - OFF
-----------------------------------
42B1B890     1 - RANDom
-----------------------------------
42B1B8A8     0 - LAN
42B1B8A8     1 - TRIGger
-----------------------------------
42B1B928     4 - CRCerror
42B1B928     5 - PPERror
42B1B928     7 - SCMid
42B1B928     8 - SCData
42B1B928     9 - FCData
-----------------------------------
42B1B960     2 - LABel
42B1B960     4 - LBITs
42B1B960     5 - PERRor
42B1B960     6 - WERRor
42B1B960     7 - GERRor
42B1B960     8 - WGERrors
42B1B960     9 - ALLerrors
-----------------------------------
42B1B9D8    26 - FUNC1
42B1B9D8    26 - FUNCTION1
42B1B9D8    26 - MATH1
42B1B9D8    27 - FUNC2
42B1B9D8    27 - FUNCTION2
42B1B9D8    27 - MATH2
42B1B9D8    28 - FUNC3
42B1B9D8    28 - FUNCTION3
42B1B9D8    28 - MATH3
42B1B9D8    57 - FFT
42B1B9D8    57 - FFT1
42B1B9D8    29 - FUNC4
42B1B9D8    29 - FUNCTION4
42B1B9D8    29 - MATH4
42B1B9D8    27 - FUNC
42B1B9D8    27 - FUNCTION
42B1B9D8    27 - MATH
42B1B9D8 65535 - NONE
-----------------------------------
42B1B9E8     1 - ALL
-----------------------------------
42B1BA18     0 - FRAMe
42B1BA18     1 - CYCLe
42B1BA18     2 - DATA
42B1BA18     3 - HERRor
42B1BA18     4 - FERRor
42B1BA18     5 - AERRor
-----------------------------------
42B1BA50     0 - DSTArt
42B1BA50     2 - CSTArt
42B1BA50     7 - RTA
42B1BA50     8 - RTA11
42B1BA50     4 - PERRor
42B1BA50     5 - SERRor
42B1BA50     6 - MERRor
-----------------------------------
42B1BA70     1 - BINary
42B1BA70     0 - HEX
42B1BA70     3 - DECimal
-----------------------------------
42B1BAB8     2 - RDATa
42B1BAB8     3 - RD1
42B1BAB8     4 - RD0
42B1BAB8     5 - RDX
42B1BAB8     8 - TDATa
42B1BAB8     9 - TD1
42B1BAB8    10 - TD0
42B1BAB8    11 - TDX
42B1BAB8    12 - PARityerror
42B1BAB8    13 - AERRor
-----------------------------------
42B1BAE8     0 - EQUal
42B1BAE8     1 - NOTequal
42B1BAE8     2 - LESSthan
42B1BAE8     3 - GREaterthan
42B1BAE8     4 - INRange
42B1BAE8     5 - OUTRange
-----------------------------------
42B1BB48     6 - NACKnowledge
42B1BB48    13 - ANACk
42B1BB48     7 - RESTart
42B1BB48    12 - READEprom
42B1BB48     2 - READ7
42B1BB48     2 - READ
42B1BB48    14 - R7D2
42B1BB48    14 - R7DATA2
42B1BB48     4 - WRIT7
42B1BB48     4 - WRITE7
42B1BB48     4 - WRITe
42B1BB48    15 - W7D2
42B1BB48    15 - W7DATA2
42B1BB48    16 - ADDRess
-----------------------------------
42B1BB60     0 - MOSI
42B1BB60     1 - MISO
-----------------------------------
42B1BB8C     1 - ID
42B1BB8C     2 - DATA
42B1BB8C     3 - ERRor
42B1BB8C     6 - FRAMe
42B1BB8C     7 - FSIGnal
-----------------------------------
42B1BBAC     1 - RIGHt
42B1BBAC     2 - LEFT
42B1BBAC     0 - EITHer
-----------------------------------
42B1BBD0     1 - GREaterthan
42B1BBD0     0 - LESSthan
42B1BBD0     2 - EQUal
42B1BBD0     3 - NOTequal
-----------------------------------
42B1BC2C     5 - ERRor
42B1BC2C     2 - IDEither
42B1BC2C     1 - IDData
42B1BC2C     0 - IDRemote
42B1BC2C     3 - DATA
42B1BC2C     6 - ALLerrors
42B1BC2C     8 - OVERload
42B1BC2C     9 - MESSage
42B1BC2C    10 - MSIGnal
42B1BC2C    12 - FORMerror
42B1BC2C    13 - STUFferror
42B1BC2C    15 - CRCerror
42B1BC2C     7 - ACKerror
-----------------------------------
42B1BC44     0 - STANdard
42B1BC44     1 - EXTended
-----------------------------------
42B1BC94     0 - OFF
42B1BC94     6 - SER1
42B1BC94     6 - SERIAL1
42B1BC94     6 - SERial
42B1BC94     7 - SER2
42B1BC94     7 - SERIAL2
42B1BC94     1 - EDGE
42B1BC94     2 - GLITch
42B1BC94     3 - TRANsition
42B1BC94     5 - PEAK
42B1BC94     4 - RUNT
-----------------------------------
42B1BCB8     0 - NONE
42B1BCB8     1 - SOP
42B1BCB8     2 - SPRime
42B1BCB8     3 - SDPRime
-----------------------------------
42B1BD18     0 - SCX
42B1BD18     1 - STATus
42B1BD18     2 - GBCap
42B1BD18     3 - GBSTatus
42B1BD18     4 - BCAP
42B1BD18     5 - GMINfo
42B1BD18     6 - MINFo
42B1BD18     7 - SREQuest
42B1BD18     8 - SRESponse
42B1BD18     9 - FREQuest
42B1BD18    10 - FRESponse
42B1BD18    11 - PSTatus
42B1BD18    12 - CINFo
42B1BD18    13 - CCODes
-----------------------------------
42B1BD54     0 - SRCap
42B1BD54     1 - REQuest
42B1BD54     2 - BIST
42B1BD54     3 - SNCap
42B1BD54     4 - BSTatus
42B1BD54     5 - ALERt
42B1BD54     6 - GCINfo
42B1BD54     7 - VDEFined
-----------------------------------
42B1BDCC     0 - GOODcrc
42B1BDCC     1 - GOTOmin
42B1BDCC     2 - ACCept
42B1BDCC     3 - REJect
42B1BDCC     4 - PING
42B1BDCC     5 - PSRDy
42B1BDCC     6 - GSRCap
42B1BDCC     7 - GSNCap
42B1BDCC     8 - DRSWap
42B1BDCC     9 - PRSWap
42B1BDCC    10 - VCSWap
42B1BDCC    11 - WAIT
42B1BDCC    12 - SRST
42B1BDCC    13 - GSCX
42B1BDCC    14 - GSTatus
42B1BDCC    15 - FRSWap
42B1BDCC    16 - GPSTatus
42B1BDCC    17 - GCCodes
-----------------------------------
42B1BDF0     0 - CMESsage
42B1BDF0     1 - DMESsage
42B1BDF0     2 - EMESsage
42B1BDF0     3 - VALue
-----------------------------------
42B1BE44     0 - PSTart
42B1BE44     1 - EOP
42B1BE44     2 - SOP
42B1BE44     3 - SPRime
42B1BE44     4 - SDPRime
42B1BE44     5 - SPDebug
42B1BE44     6 - SDPDebug
42B1BE44     7 - HRST
42B1BE44     8 - CRST
42B1BE44     9 - CRCerror
42B1BE44    10 - PERRor
42B1BE44    11 - HEADer
-----------------------------------
42B1BE5C     0 - SOF
42B1BE5C     1 - VALue
-----------------------------------
42B1BE74     1 - HIGH
42B1BE74     0 - LOW
-----------------------------------
42B1BE80     0 - HIGH
42B1BE80     1 - LOW
-----------------------------------
42B1BEA0     0 - SOF
42B1BEA0     1 - VALue
42B1BEA0     2 - MERRor
-----------------------------------
42B1BEB8     0 - RISing
42B1BEB8     1 - FALLing
-----------------------------------
42B1BED0     0 - BIT
42B1BED0     1 - WORD
-----------------------------------
42B1BF3C     0 - SOF
42B1BF3C     1 - EOF
42B1BF3C     2 - PTYPe
42B1BF3C     3 - ID
42B1BF3C     4 - DATA
42B1BF3C     5 - LDATa
42B1BF3C     6 - CRCerror
42B1BF3C     7 - PARityerror
42B1BF3C     8 - IBSerror
42B1BF3C     9 - IFSerror
42B1BF3C    10 - FRAMingerror
42B1BF3C    11 - DLENgtherror
42B1BF3C    12 - SAMPleerror
42B1BF3C    13 - ALLerrors
42B1BF3C    14 - SLEepframe
42B1BF3C    15 - WAKeuppulse
-----------------------------------
42B1BF54     0 - SHORt
42B1BF54     1 - LONG
-----------------------------------
42B1BFA4     0 - SFCMessage
42B1BFA4     1 - SSCMessage
42B1BFA4     2 - FCCerror
42B1BFA4     3 - SCCerror
42B1BFA4     4 - CRCerror
42B1BFA4     5 - PPERror
42B1BFA4     6 - TOLerror
42B1BFA4     7 - SCMid
42B1BFA4     8 - SCData
42B1BFA4     9 - FCData
42B1BFA4    10 - SSPerror
-----------------------------------
42B1BFBC     0 - MSNFirst
42B1BFBC     1 - LSNFirst
-----------------------------------
42B1BFEC     0 - NIBBles
42B1BFEC     1 - FSIGnal
42B1BFEC     2 - FSSerial
42B1BFEC     3 - FESerial
42B1BFEC     4 - SSERial
42B1BFEC     5 - ESERial
-----------------------------------
42B1C004     0 - LEGacy
42B1C004     1 - RECommended
-----------------------------------
42B1C024     1 - DECimal
42B1C024     0 - HEXadecimal
42B1C024     2 - SYMBolic
-----------------------------------
42B1C044     0 - OFF
42B1C044     1 - ON
42B1C044     2 - SPC
-----------------------------------
42B1C050     0 - LOW
42B1C050     1 - HIGH
-----------------------------------
42B1C074     0 - PRE
42B1C074     1 - ERR
42B1C074     2 - SPLit
42B1C074     3 - PING
-----------------------------------
42B1C098     0 - ACK
42B1C098     1 - NAK
42B1C098     2 - STALl
42B1C098     3 - NYET
-----------------------------------
42B1C0BC     0 - DATA0
42B1C0BC     1 - DATA1
42B1C0BC     2 - DATA2
42B1C0BC     3 - MDATa
-----------------------------------
42B1C0E0     0 - OUT
42B1C0E0     1 - IN
42B1C0E0     3 - SETup
42B1C0E0     2 - SOF
-----------------------------------
42B1C220     0 - CHAN1
42B1C220     0 - CHANNEL1
42B1C220     0 - ANAL1
42B1C220     0 - ANALOG1
42B1C220     1 - CHAN2
42B1C220     1 - CHANNEL2
42B1C220     1 - ANAL2
42B1C220     1 - ANALOG2
42B1C220     2 - CHAN3
42B1C220     2 - CHANNEL3
42B1C220     2 - ANAL3
42B1C220     2 - ANALOG3
42B1C220     3 - CHAN4
42B1C220     3 - CHANNEL4
42B1C220     3 - ANAL4
42B1C220     3 - ANALOG4
42B1C220    10 - DIG0
42B1C220    10 - DIGITAL0
42B1C220    11 - DIG1
42B1C220    11 - DIGITAL1
42B1C220    12 - DIG2
42B1C220    12 - DIGITAL2
42B1C220    13 - DIG3
42B1C220    13 - DIGITAL3
42B1C220    14 - DIG4
42B1C220    14 - DIGITAL4
42B1C220    15 - DIG5
42B1C220    15 - DIGITAL5
42B1C220    16 - DIG6
42B1C220    16 - DIGITAL6
42B1C220    17 - DIG7
42B1C220    17 - DIGITAL7
42B1C220    18 - DIG8
42B1C220    18 - DIGITAL8
42B1C220    19 - DIG9
42B1C220    19 - DIGITAL9
42B1C220    20 - DIG10
42B1C220    20 - DIGITAL10
42B1C220    21 - DIG11
42B1C220    21 - DIGITAL11
42B1C220    22 - DIG12
42B1C220    22 - DIGITAL12
42B1C220    23 - DIG13
42B1C220    23 - DIGITAL13
42B1C220    24 - DIG14
42B1C220    24 - DIGITAL14
42B1C220    25 - DIG15
42B1C220    25 - DIGITAL15
-----------------------------------
42B1C230     0 - HEX
42B1C230     1 - BINary
42B1C230     2 - ASCii
42B1C230     3 - DECimal
-----------------------------------
42B1C29C     0 - SOP
42B1C29C     1 - EOP
42B1C29C     2 - ENTersuspend
42B1C29C     3 - EXITsuspend
42B1C29C     4 - RESet
42B1C29C     5 - TOKen
42B1C29C     6 - DATA
42B1C29C     7 - HANDshake
42B1C29C     8 - SPECial
42B1C29C     9 - ALLerrors
42B1C29C    10 - PIDerror
42B1C29C    11 - CRC5error
42B1C29C    12 - CRC16error
42B1C29C    13 - GLITcherror
42B1C29C    14 - STUFFerror
42B1C29C    15 - SE1error
-----------------------------------
42B1C2BC     0 - LOW
42B1C2BC     1 - FULL
42B1C2BC     2 - HIGH
-----------------------------------
42B1C2DC     0 - A
42B1C2DC     1 - B
42B1C2DC     2 - DIFFerential
-----------------------------------
42B1C2FC     0 - HIGH
42B1C2FC     1 - LOW
42B1C2FC     2 - USER
-----------------------------------
42B1C31C     0 - LDSDi
42B1C31C     1 - LDSSm
42B1C31C     2 - LDATa
-----------------------------------
42B1C378     0 - WSTArt
42B1C378     1 - WSTOp
42B1C378     2 - LABel
42B1C378     4 - LBITs
42B1C378     5 - PERRor
42B1C378     6 - WERRor
42B1C378     7 - GERRor
42B1C378     8 - WGERrors
42B1C378     9 - ALLerrors
42B1C378     3 - LRANge
42B1C378    10 - ABITs
42B1C378    12 - AOBits
42B1C378    11 - AZBits
-----------------------------------
42B1C3BC     0 - DSTArt
42B1C3BC     1 - DSTOp
42B1C3BC     2 - CSTArt
42B1C3BC     3 - CSTOp
42B1C3BC     7 - RTA
42B1C3BC     8 - RTA11
42B1C3BC     4 - PERRor
42B1C3BC     5 - SERRor
42B1C3BC     6 - MERRor
-----------------------------------
42B1C3F8     0 - EQUal
42B1C3F8     1 - NOTequal
42B1C3F8     2 - LESSthan
42B1C3F8     3 - GREaterthan
42B1C3F8     4 - INRange
42B1C3F8     5 - OUTRange
42B1C3F8     6 - INCReasing
42B1C3F8     7 - DECReasing
-----------------------------------
42B1C410     0 - LEFT
42B1C410     1 - RIGHt
-----------------------------------
42B1C430     0 - I2S
42B1C430     1 - LJ
42B1C430     2 - RJ
-----------------------------------
42B1C444     0 - OFF
-----------------------------------
42B1C468     0 - LESSthan
42B1C468     1 - GREaterthan
42B1C468     2 - EQUal
42B1C468     3 - NOTequal
-----------------------------------
42B1C4C4     0 - RSTArt
42B1C4C4     1 - RSTOp
42B1C4C4     2 - RDATa
42B1C4C4     3 - RD1
42B1C4C4     4 - RD0
42B1C4C4     5 - RDX
42B1C4C4     6 - TSTArt
42B1C4C4     7 - TSTOp
42B1C4C4     8 - TDATa
42B1C4C4     9 - TD1
42B1C4C4    10 - TD0
42B1C4C4    11 - TDX
42B1C4C4    12 - PARityerror
-----------------------------------
42B1C4D0     0 - LOW
42B1C4D0     1 - HIGH
-----------------------------------
42B1C4F0     2 - NONE
42B1C4F0     1 - ODD
42B1C4F0     0 - EVEN
-----------------------------------
42B1C4FC 65535 - OFF
-----------------------------------
42B1C634     0 - CHAN1
42B1C634     0 - CHANNEL1
42B1C634     0 - ANAL1
42B1C634     0 - ANALOG1
42B1C634     1 - CHAN2
42B1C634     1 - CHANNEL2
42B1C634     1 - ANAL2
42B1C634     1 - ANALOG2
42B1C634     2 - CHAN3
42B1C634     2 - CHANNEL3
42B1C634     2 - ANAL3
42B1C634     2 - ANALOG3
42B1C634     3 - CHAN4
42B1C634     3 - CHANNEL4
42B1C634     3 - ANAL4
42B1C634     3 - ANALOG4
42B1C634    10 - DIG0
42B1C634    10 - DIGITAL0
42B1C634    11 - DIG1
42B1C634    11 - DIGITAL1
42B1C634    12 - DIG2
42B1C634    12 - DIGITAL2
42B1C634    13 - DIG3
42B1C634    13 - DIGITAL3
42B1C634    14 - DIG4
42B1C634    14 - DIGITAL4
42B1C634    15 - DIG5
42B1C634    15 - DIGITAL5
42B1C634    16 - DIG6
42B1C634    16 - DIGITAL6
42B1C634    17 - DIG7
42B1C634    17 - DIGITAL7
42B1C634    18 - DIG8
42B1C634    18 - DIGITAL8
42B1C634    19 - DIG9
42B1C634    19 - DIGITAL9
42B1C634    20 - DIG10
42B1C634    20 - DIGITAL10
42B1C634    21 - DIG11
42B1C634    21 - DIGITAL11
42B1C634    22 - DIG12
42B1C634    22 - DIGITAL12
42B1C634    23 - DIG13
42B1C634    23 - DIGITAL13
42B1C634    24 - DIG14
42B1C634    24 - DIGITAL14
42B1C634    25 - DIG15
42B1C634    25 - DIGITAL15
42B1C634     4 - EXTernal
-----------------------------------
42B1C63C     0 - OFF
-----------------------------------
42B1C654     0 - A
42B1C654     1 - B
-----------------------------------
42B1C66C     1 - ISO
42B1C66C     0 - NISO
-----------------------------------
42B1C684     1 - LSBFirst
42B1C684     0 - MSBFirst
-----------------------------------
42B1C69C     0 - BIT7
42B1C69C     1 - BIT8
-----------------------------------
42B1C710     0 - NONE
42B1C710     0 - OFF
42B1C710     1 - IIC
42B1C710     2 - SPI
42B1C710     3 - CAN
42B1C710     4 - LIN
42B1C710     5 - FLEXray
42B1C710     6 - UART
42B1C710     7 - I2S
42B1C710     8 - M1553
42B1C710     9 - A429
42B1C710    15 - USB
42B1C710    10 - SENT
42B1C710    11 - CXPI
42B1C710    12 - MANChester
42B1C710    13 - NRZ
42B1C710    14 - USBPd
-----------------------------------
42B1C734     1 - BINary
42B1C734     0 - HEX
42B1C734     2 - ASCii
42B1C734     3 - DECimal
-----------------------------------
42B1C740     0 - MOSI
42B1C740     1 - MISO
-----------------------------------
42B1C764     1 - CHIPselect
42B1C764     0 - NCHipselect
42B1C764     0 - NOTC
42B1C764     3 - TIMeout
-----------------------------------
42B1C77C     0 - HEXadecimal
42B1C77C     1 - SYMBolic
-----------------------------------
42B1C79C     0 - LIN13
42B1C79C     1 - LIN13NLC
42B1C79C     2 - LIN20
-----------------------------------
42B1C7D4     0 - SYNCbreak
42B1C7D4     1 - ID
42B1C7D4     2 - DATA
42B1C7D4     4 - PARityerror
42B1C7D4     5 - CSUMerror
42B1C7D4     6 - FRAMe
42B1C7D4     7 - FSIGnal
-----------------------------------
42B1C7F4     6 - LIN
42B1C7F4     2 - RX
42B1C7F4     3 - TX
-----------------------------------
42B1C8B4     0 - STARt
42B1C8B4     1 - STOP
42B1C8B4     6 - NACKnowledge
42B1C8B4    13 - ANACk
42B1C8B4     7 - RESTart
42B1C8B4    12 - READEprom
42B1C8B4     2 - READ7
42B1C8B4     2 - READ
42B1C8B4     3 - NOTR7
42B1C8B4     3 - NOTREAD7
42B1C8B4     3 - NOTRead
42B1C8B4    14 - R7D2
42B1C8B4    14 - R7DATA2
42B1C8B4     4 - WRIT7
42B1C8B4     4 - WRITE7
42B1C8B4     4 - WRITe
42B1C8B4     5 - NOTW7
42B1C8B4     5 - NOTWRITE7
42B1C8B4     5 - NOTWrite
42B1C8B4    15 - W7D2
42B1C8B4    15 - W7DATA2
42B1C8B4     8 - READ10
42B1C8B4     9 - NOTR10
42B1C8B4     9 - NOTREAD10
42B1C8B4    10 - WRIT10
42B1C8B4    10 - WRITE10
42B1C8B4    11 - NOTW10
42B1C8B4    11 - NOTWRITE10
42B1C8B4    16 - ADDRess
42B1C8B4    17 - DNACk
-----------------------------------
42B1C8D4     0 - ALL
42B1C8D4     4 - HCRC
42B1C8D4     5 - FCRC
-----------------------------------
42B1C918     0 - ALL
42B1C918     1 - STARtup
42B1C918     2 - NULL
42B1C918     3 - SYNC
42B1C918     5 - NORMal
42B1C918     6 - NSTArtup
42B1C918     7 - NNULl
42B1C918     8 - NSYNc
42B1C918     2 - ERRor
-----------------------------------
42B1C944     0 - WAKeup
42B1C944     1 - TSS
42B1C944     2 - BSS
42B1C944     3 - FES
42B1C944     3 - DTS
-----------------------------------
42B1C964     0 - FRAMe
42B1C964     2 - ERRor
42B1C964     7 - EVENt
-----------------------------------
42B1C970     0 - HEXadecimal
42B1C970     1 - SYMBolic
-----------------------------------
42B1CA00     4 - SOF
42B1CA00     5 - ERRor
42B1CA00     2 - IDEither
42B1CA00     1 - IDData
42B1CA00     0 - IDRemote
42B1CA00     3 - DATA
42B1CA00     6 - ALLerrors
42B1CA00     7 - ACKerror
42B1CA00     8 - OVERload
42B1CA00     9 - MESSage
42B1CA00    10 - MSIGnal
42B1CA00    11 - FDData
42B1CA00    12 - FORMerror
42B1CA00    13 - STUFferror
42B1CA00    14 - SPECerror
42B1CA00    15 - CRCerror
42B1CA00    16 - BRSBit
42B1CA00    17 - CRCDbit
42B1CA00    18 - EOF
42B1CA00    19 - EBActive
42B1CA00    20 - EBPassive
42B1CA00    21 - FDMSignal
-----------------------------------
42B1CA38     0 - CANH
42B1CA38     1 - CANL
42B1CA38     2 - RX
42B1CA38     3 - TX
42B1CA38     4 - DIFL
42B1CA38     4 - DIFFerential
42B1CA38     5 - DIFH
-----------------------------------
42B1CA94     0 - COLor
42B1CA94     1 - GRAYscale
42B1CA94 65535 - NONE
-----------------------------------
42B1CAAC     1 - ALL
42B1CAAC     0 - CURRent
-----------------------------------
42B1CAD8     8 - CSV
42B1CAD8    12 - ASCiixy
42B1CAD8    17 - BINary
42B1CAD8    16 - ALB
42B1CAD8 65535 - NONE
-----------------------------------
42B1CB08     3 - TIFF
42B1CB08     6 - BMP
42B1CB08     6 - BMP24bit
42B1CB08     5 - BMP8bit
42B1CB08     7 - PNG
42B1CB08 65535 - NONE
-----------------------------------
42B1CB20     1 - GRATicule
42B1CB20     0 - SCReen
-----------------------------------
42B1CD60     0 - CHAN1
42B1CD60     0 - CHANNEL1
42B1CD60     0 - ANAL1
42B1CD60     0 - ANALOG1
42B1CD60     1 - CHAN2
42B1CD60     1 - CHANNEL2
42B1CD60     1 - ANAL2
42B1CD60     1 - ANALOG2
42B1CD60     2 - CHAN3
42B1CD60     2 - CHANNEL3
42B1CD60     2 - ANAL3
42B1CD60     2 - ANALOG3
42B1CD60     3 - CHAN4
42B1CD60     3 - CHANNEL4
42B1CD60     3 - ANAL4
42B1CD60     3 - ANALOG4
42B1CD60    10 - DIG0
42B1CD60    10 - DIGITAL0
42B1CD60    11 - DIG1
42B1CD60    11 - DIGITAL1
42B1CD60    12 - DIG2
42B1CD60    12 - DIGITAL2
42B1CD60    13 - DIG3
42B1CD60    13 - DIGITAL3
42B1CD60    14 - DIG4
42B1CD60    14 - DIGITAL4
42B1CD60    15 - DIG5
42B1CD60    15 - DIGITAL5
42B1CD60    16 - DIG6
42B1CD60    16 - DIGITAL6
42B1CD60    17 - DIG7
42B1CD60    17 - DIGITAL7
42B1CD60    18 - DIG8
42B1CD60    18 - DIGITAL8
42B1CD60    19 - DIG9
42B1CD60    19 - DIGITAL9
42B1CD60    20 - DIG10
42B1CD60    20 - DIGITAL10
42B1CD60    21 - DIG11
42B1CD60    21 - DIGITAL11
42B1CD60    22 - DIG12
42B1CD60    22 - DIGITAL12
42B1CD60    23 - DIG13
42B1CD60    23 - DIGITAL13
42B1CD60    24 - DIG14
42B1CD60    24 - DIGITAL14
42B1CD60    25 - DIG15
42B1CD60    25 - DIGITAL15
42B1CD60    26 - FUNC1
42B1CD60    26 - FUNCTION1
42B1CD60    26 - MATH1
42B1CD60    27 - FUNC2
42B1CD60    27 - FUNCTION2
42B1CD60    27 - MATH2
42B1CD60    28 - FUNC3
42B1CD60    28 - FUNCTION3
42B1CD60    28 - MATH3
42B1CD60    57 - FFT
42B1CD60    57 - FFT1
42B1CD60    29 - FUNC4
42B1CD60    29 - FUNCTION4
42B1CD60    29 - MATH4
42B1CD60    27 - FUNC
42B1CD60    27 - FUNCTION
42B1CD60    27 - MATH
42B1CD60    45 - POD1
42B1CD60    45 - LCHAN0_7
42B1CD60    46 - POD2
42B1CD60    46 - LCHAN8_15
42B1CD60    30 - BUS1
42B1CD60    31 - BUS2
42B1CD60    32 - SBUS1
42B1CD60    32 - SBUS
42B1CD60    33 - SBUS2
42B1CD60    36 - WMEM1
42B1CD60    36 - WMEMORY1
42B1CD60    37 - WMEM2
42B1CD60    37 - WMEMORY2
42B1CD60    38 - WMEM3
42B1CD60    38 - WMEMORY3
42B1CD60    39 - WMEM4
42B1CD60    39 - WMEMORY4
42B1CD60    40 - HIST
42B1CD60    40 - HISTOGRAM
42B1CD60    40 - HIST1
42B1CD60    40 - HISTOGRAM1
42B1CD60    41 - HIST2
42B1CD60    41 - HISTOGRAM2
42B1CD60    42 - HIST3
42B1CD60    42 - HISTOGRAM3
42B1CD60    43 - HIST4
42B1CD60    43 - HISTOGRAM4
-----------------------------------
42B1CF34     0 - CHAN1
42B1CF34     0 - CHANNEL1
42B1CF34     0 - ANAL1
42B1CF34     0 - ANALOG1
42B1CF34     1 - CHAN2
42B1CF34     1 - CHANNEL2
42B1CF34     1 - ANAL2
42B1CF34     1 - ANALOG2
42B1CF34     2 - CHAN3
42B1CF34     2 - CHANNEL3
42B1CF34     2 - ANAL3
42B1CF34     2 - ANALOG3
42B1CF34     3 - CHAN4
42B1CF34     3 - CHANNEL4
42B1CF34     3 - ANAL4
42B1CF34     3 - ANALOG4
42B1CF34    10 - DIG0
42B1CF34    10 - DIGITAL0
42B1CF34    11 - DIG1
42B1CF34    11 - DIGITAL1
42B1CF34    12 - DIG2
42B1CF34    12 - DIGITAL2
42B1CF34    13 - DIG3
42B1CF34    13 - DIGITAL3
42B1CF34    14 - DIG4
42B1CF34    14 - DIGITAL4
42B1CF34    15 - DIG5
42B1CF34    15 - DIGITAL5
42B1CF34    16 - DIG6
42B1CF34    16 - DIGITAL6
42B1CF34    17 - DIG7
42B1CF34    17 - DIGITAL7
42B1CF34    18 - DIG8
42B1CF34    18 - DIGITAL8
42B1CF34    19 - DIG9
42B1CF34    19 - DIGITAL9
42B1CF34    20 - DIG10
42B1CF34    20 - DIGITAL10
42B1CF34    21 - DIG11
42B1CF34    21 - DIGITAL11
42B1CF34    22 - DIG12
42B1CF34    22 - DIGITAL12
42B1CF34    23 - DIG13
42B1CF34    23 - DIGITAL13
42B1CF34    24 - DIG14
42B1CF34    24 - DIGITAL14
42B1CF34    25 - DIG15
42B1CF34    25 - DIGITAL15
42B1CF34    26 - FUNC1
42B1CF34    26 - FUNCTION1
42B1CF34    26 - MATH1
42B1CF34    27 - FUNC2
42B1CF34    27 - FUNCTION2
42B1CF34    27 - MATH2
42B1CF34    28 - FUNC3
42B1CF34    28 - FUNCTION3
42B1CF34    28 - MATH3
42B1CF34    57 - FFT
42B1CF34    57 - FFT1
42B1CF34    29 - FUNC4
42B1CF34    29 - FUNCTION4
42B1CF34    29 - MATH4
42B1CF34    27 - FUNC
42B1CF34    27 - FUNCTION
42B1CF34    27 - MATH
42B1CF34    30 - BUS1
42B1CF34    31 - BUS2
42B1CF34    32 - SBUS1
42B1CF34    32 - SBUS
42B1CF34    33 - SBUS2
42B1CF34    45 - POD1
42B1CF34    45 - LCHAN0_7
42B1CF34    46 - POD2
42B1CF34    46 - LCHAN8_15
-----------------------------------
42B1CF60     0 - INSTrument
42B1CF60     1 - BOARd
-----------------------------------
42B1CF74     1 - ALL
42B1CF74     0 - DISPlayed
-----------------------------------
42B1CF88     1 - NORMal
42B1CF88     0 - CURRent
-----------------------------------
42B1D114     0 - CHAN1
42B1D114     0 - CHANNEL1
42B1D114     0 - ANAL1
42B1D114     0 - ANALOG1
42B1D114     1 - CHAN2
42B1D114     1 - CHANNEL2
42B1D114     1 - ANAL2
42B1D114     1 - ANALOG2
42B1D114     2 - CHAN3
42B1D114     2 - CHANNEL3
42B1D114     2 - ANAL3
42B1D114     2 - ANALOG3
42B1D114     3 - CHAN4
42B1D114     3 - CHANNEL4
42B1D114     3 - ANAL4
42B1D114     3 - ANALOG4
42B1D114    10 - DIG0
42B1D114    10 - DIGITAL0
42B1D114    11 - DIG1
42B1D114    11 - DIGITAL1
42B1D114    12 - DIG2
42B1D114    12 - DIGITAL2
42B1D114    13 - DIG3
42B1D114    13 - DIGITAL3
42B1D114    14 - DIG4
42B1D114    14 - DIGITAL4
42B1D114    15 - DIG5
42B1D114    15 - DIGITAL5
42B1D114    16 - DIG6
42B1D114    16 - DIGITAL6
42B1D114    17 - DIG7
42B1D114    17 - DIGITAL7
42B1D114    18 - DIG8
42B1D114    18 - DIGITAL8
42B1D114    19 - DIG9
42B1D114    19 - DIGITAL9
42B1D114    20 - DIG10
42B1D114    20 - DIGITAL10
42B1D114    21 - DIG11
42B1D114    21 - DIGITAL11
42B1D114    22 - DIG12
42B1D114    22 - DIGITAL12
42B1D114    23 - DIG13
42B1D114    23 - DIGITAL13
42B1D114    24 - DIG14
42B1D114    24 - DIGITAL14
42B1D114    25 - DIG15
42B1D114    25 - DIGITAL15
42B1D114    45 - POD1
42B1D114    45 - LCHAN0_7
42B1D114    46 - POD2
42B1D114    46 - LCHAN8_15
42B1D114    58 - DISable
42B1D114    59 - ENABle
-----------------------------------
42B1D138     1 - BMP
42B1D138     2 - BMP8bit
42B1D138     3 - PNG
42B1D138     5 - COLor
42B1D138     5 - HIRes
42B1D138     6 - GRAYscale
42B1D138     6 - LORes
42B1D138     7 - PRIN0
42B1D138     7 - PRINTER0
42B1D138     7 - PARallel
42B1D138     8 - PRIN1
42B1D138     8 - PRINTER1
42B1D138    10 - NOFactors
42B1D138     9 - FACTors
-----------------------------------
42B1D328     0 - CHAN1
42B1D328     0 - CHANNEL1
42B1D328     0 - ANAL1
42B1D328     0 - ANALOG1
42B1D328     1 - CHAN2
42B1D328     1 - CHANNEL2
42B1D328     1 - ANAL2
42B1D328     1 - ANALOG2
42B1D328     2 - CHAN3
42B1D328     2 - CHANNEL3
42B1D328     2 - ANAL3
42B1D328     2 - ANALOG3
42B1D328     3 - CHAN4
42B1D328     3 - CHANNEL4
42B1D328     3 - ANAL4
42B1D328     3 - ANALOG4
42B1D328    10 - DIG0
42B1D328    10 - DIGITAL0
42B1D328    11 - DIG1
42B1D328    11 - DIGITAL1
42B1D328    12 - DIG2
42B1D328    12 - DIGITAL2
42B1D328    13 - DIG3
42B1D328    13 - DIGITAL3
42B1D328    14 - DIG4
42B1D328    14 - DIGITAL4
42B1D328    15 - DIG5
42B1D328    15 - DIGITAL5
42B1D328    16 - DIG6
42B1D328    16 - DIGITAL6
42B1D328    17 - DIG7
42B1D328    17 - DIGITAL7
42B1D328    18 - DIG8
42B1D328    18 - DIGITAL8
42B1D328    19 - DIG9
42B1D328    19 - DIGITAL9
42B1D328    20 - DIG10
42B1D328    20 - DIGITAL10
42B1D328    21 - DIG11
42B1D328    21 - DIGITAL11
42B1D328    22 - DIG12
42B1D328    22 - DIGITAL12
42B1D328    23 - DIG13
42B1D328    23 - DIGITAL13
42B1D328    24 - DIG14
42B1D328    24 - DIGITAL14
42B1D328    25 - DIG15
42B1D328    25 - DIGITAL15
42B1D328    26 - FUNC1
42B1D328    26 - FUNCTION1
42B1D328    26 - MATH1
42B1D328    27 - FUNC2
42B1D328    27 - FUNCTION2
42B1D328    27 - MATH2
42B1D328    28 - FUNC3
42B1D328    28 - FUNCTION3
42B1D328    28 - MATH3
42B1D328    57 - FFT
42B1D328    57 - FFT1
42B1D328    29 - FUNC4
42B1D328    29 - FUNCTION4
42B1D328    29 - MATH4
42B1D328    27 - FUNC
42B1D328    27 - FUNCTION
42B1D328    27 - MATH
42B1D328    36 - WMEM1
42B1D328    36 - WMEMORY1
42B1D328    37 - WMEM2
42B1D328    37 - WMEMORY2
42B1D328    38 - WMEM3
42B1D328    38 - WMEMORY3
42B1D328    39 - WMEM4
42B1D328    39 - WMEMORY4
42B1D328 65535 - NONE
42B1D328    50 - AUTO
42B1D328    51 - MANual
-----------------------------------
42B1D334     0 - AUTO
42B1D334     1 - MANual
-----------------------------------
42B1D3B4     1 - POSitive
42B1D3B4     1 - RISing
42B1D3B4     0 - NEGative
42B1D3B4     0 - FALLing
42B1D3B4     3 - EITHer
42B1D3B4     3 - BOTH
-----------------------------------
42B1D3DC     1 - INFinite
-----------------------------------
42B1D408     0 - MAIN
42B1D408     0 - ALL
42B1D408     1 - ZOOM
42B1D408     2 - AUTO
42B1D408     3 - GATE
-----------------------------------
42B1D440     7 - ON
42B1D440     0 - CURRent
42B1D440     5 - MEAN
42B1D440     3 - MINimum
42B1D440     4 - MAXimum
42B1D440     6 - STDDev
42B1D440     2 - COUNt
-----------------------------------
42B1D484     0 - T1090
42B1D484     1 - T2080
42B1D484     2 - VOLTage
-----------------------------------
42B1D668     0 - CHAN1
42B1D668     0 - CHANNEL1
42B1D668     0 - ANAL1
42B1D668     0 - ANALOG1
42B1D668     1 - CHAN2
42B1D668     1 - CHANNEL2
42B1D668     1 - ANAL2
42B1D668     1 - ANALOG2
42B1D668     2 - CHAN3
42B1D668     2 - CHANNEL3
42B1D668     2 - ANAL3
42B1D668     2 - ANALOG3
42B1D668     3 - CHAN4
42B1D668     3 - CHANNEL4
42B1D668     3 - ANAL4
42B1D668     3 - ANALOG4
42B1D668    10 - DIG0
42B1D668    10 - DIGITAL0
42B1D668    11 - DIG1
42B1D668    11 - DIGITAL1
42B1D668    12 - DIG2
42B1D668    12 - DIGITAL2
42B1D668    13 - DIG3
42B1D668    13 - DIGITAL3
42B1D668    14 - DIG4
42B1D668    14 - DIGITAL4
42B1D668    15 - DIG5
42B1D668    15 - DIGITAL5
42B1D668    16 - DIG6
42B1D668    16 - DIGITAL6
42B1D668    17 - DIG7
42B1D668    17 - DIGITAL7
42B1D668    18 - DIG8
42B1D668    18 - DIGITAL8
42B1D668    19 - DIG9
42B1D668    19 - DIGITAL9
42B1D668    20 - DIG10
42B1D668    20 - DIGITAL10
42B1D668    21 - DIG11
42B1D668    21 - DIGITAL11
42B1D668    22 - DIG12
42B1D668    22 - DIGITAL12
42B1D668    23 - DIG13
42B1D668    23 - DIGITAL13
42B1D668    24 - DIG14
42B1D668    24 - DIGITAL14
42B1D668    25 - DIG15
42B1D668    25 - DIGITAL15
42B1D668    26 - FUNC1
42B1D668    26 - FUNCTION1
42B1D668    26 - MATH1
42B1D668    27 - FUNC2
42B1D668    27 - FUNCTION2
42B1D668    27 - MATH2
42B1D668    28 - FUNC3
42B1D668    28 - FUNCTION3
42B1D668    28 - MATH3
42B1D668    57 - FFT
42B1D668    57 - FFT1
42B1D668    29 - FUNC4
42B1D668    29 - FUNCTION4
42B1D668    29 - MATH4
42B1D668    27 - FUNC
42B1D668    27 - FUNCTION
42B1D668    27 - MATH
42B1D668    36 - WMEM1
42B1D668    36 - WMEMORY1
42B1D668    37 - WMEM2
42B1D668    37 - WMEMORY2
42B1D668    38 - WMEM3
42B1D668    38 - WMEMORY3
42B1D668    39 - WMEM4
42B1D668    39 - WMEMORY4
42B1D668     4 - EXTernal
42B1D668    44 - CGRade
42B1D668 65535 - NONE
-----------------------------------
42B1D670     0 - DELay
42B1D670     1 - THResholds
-----------------------------------
42B1D8A0     0 - CHAN1
42B1D8A0     0 - CHANNEL1
42B1D8A0     0 - ANAL1
42B1D8A0     0 - ANALOG1
42B1D8A0     1 - CHAN2
42B1D8A0     1 - CHANNEL2
42B1D8A0     1 - ANAL2
42B1D8A0     1 - ANALOG2
42B1D8A0     2 - CHAN3
42B1D8A0     2 - CHANNEL3
42B1D8A0     2 - ANAL3
42B1D8A0     2 - ANALOG3
42B1D8A0     3 - CHAN4
42B1D8A0     3 - CHANNEL4
42B1D8A0     3 - ANAL4
42B1D8A0     3 - ANALOG4
42B1D8A0    10 - DIG0
42B1D8A0    10 - DIGITAL0
42B1D8A0    11 - DIG1
42B1D8A0    11 - DIGITAL1
42B1D8A0    12 - DIG2
42B1D8A0    12 - DIGITAL2
42B1D8A0    13 - DIG3
42B1D8A0    13 - DIGITAL3
42B1D8A0    14 - DIG4
42B1D8A0    14 - DIGITAL4
42B1D8A0    15 - DIG5
42B1D8A0    15 - DIGITAL5
42B1D8A0    16 - DIG6
42B1D8A0    16 - DIGITAL6
42B1D8A0    17 - DIG7
42B1D8A0    17 - DIGITAL7
42B1D8A0    18 - DIG8
42B1D8A0    18 - DIGITAL8
42B1D8A0    19 - DIG9
42B1D8A0    19 - DIGITAL9
42B1D8A0    20 - DIG10
42B1D8A0    20 - DIGITAL10
42B1D8A0    21 - DIG11
42B1D8A0    21 - DIGITAL11
42B1D8A0    22 - DIG12
42B1D8A0    22 - DIGITAL12
42B1D8A0    23 - DIG13
42B1D8A0    23 - DIGITAL13
42B1D8A0    24 - DIG14
42B1D8A0    24 - DIGITAL14
42B1D8A0    25 - DIG15
42B1D8A0    25 - DIGITAL15
42B1D8A0    26 - FUNC1
42B1D8A0    26 - FUNCTION1
42B1D8A0    26 - MATH1
42B1D8A0    27 - FUNC2
42B1D8A0    27 - FUNCTION2
42B1D8A0    27 - MATH2
42B1D8A0    28 - FUNC3
42B1D8A0    28 - FUNCTION3
42B1D8A0    28 - MATH3
42B1D8A0    57 - FFT
42B1D8A0    57 - FFT1
42B1D8A0    29 - FUNC4
42B1D8A0    29 - FUNCTION4
42B1D8A0    29 - MATH4
42B1D8A0    27 - FUNC
42B1D8A0    27 - FUNCTION
42B1D8A0    27 - MATH
42B1D8A0    36 - WMEM1
42B1D8A0    36 - WMEMORY1
42B1D8A0    37 - WMEM2
42B1D8A0    37 - WMEMORY2
42B1D8A0    38 - WMEM3
42B1D8A0    38 - WMEMORY3
42B1D8A0    39 - WMEM4
42B1D8A0    39 - WMEMORY4
42B1D8A0     4 - EXTernal
42B1D8A0 65535 - NONE
42B1D8A0    48 - DC
42B1D8A0    49 - AC
42B1D8A0    45 - CYCLe
42B1D8A0    46 - DISPlay
42B1D8A0    47 - AUTO
-----------------------------------
42B1DA84     0 - CHAN1
42B1DA84     0 - CHANNEL1
42B1DA84     0 - ANAL1
42B1DA84     0 - ANALOG1
42B1DA84     1 - CHAN2
42B1DA84     1 - CHANNEL2
42B1DA84     1 - ANAL2
42B1DA84     1 - ANALOG2
42B1DA84     2 - CHAN3
42B1DA84     2 - CHANNEL3
42B1DA84     2 - ANAL3
42B1DA84     2 - ANALOG3
42B1DA84     3 - CHAN4
42B1DA84     3 - CHANNEL4
42B1DA84     3 - ANAL4
42B1DA84     3 - ANALOG4
42B1DA84    10 - DIG0
42B1DA84    10 - DIGITAL0
42B1DA84    11 - DIG1
42B1DA84    11 - DIGITAL1
42B1DA84    12 - DIG2
42B1DA84    12 - DIGITAL2
42B1DA84    13 - DIG3
42B1DA84    13 - DIGITAL3
42B1DA84    14 - DIG4
42B1DA84    14 - DIGITAL4
42B1DA84    15 - DIG5
42B1DA84    15 - DIGITAL5
42B1DA84    16 - DIG6
42B1DA84    16 - DIGITAL6
42B1DA84    17 - DIG7
42B1DA84    17 - DIGITAL7
42B1DA84    18 - DIG8
42B1DA84    18 - DIGITAL8
42B1DA84    19 - DIG9
42B1DA84    19 - DIGITAL9
42B1DA84    20 - DIG10
42B1DA84    20 - DIGITAL10
42B1DA84    21 - DIG11
42B1DA84    21 - DIGITAL11
42B1DA84    22 - DIG12
42B1DA84    22 - DIGITAL12
42B1DA84    23 - DIG13
42B1DA84    23 - DIGITAL13
42B1DA84    24 - DIG14
42B1DA84    24 - DIGITAL14
42B1DA84    25 - DIG15
42B1DA84    25 - DIGITAL15
42B1DA84    26 - FUNC1
42B1DA84    26 - FUNCTION1
42B1DA84    26 - MATH1
42B1DA84    27 - FUNC2
42B1DA84    27 - FUNCTION2
42B1DA84    27 - MATH2
42B1DA84    28 - FUNC3
42B1DA84    28 - FUNCTION3
42B1DA84    28 - MATH3
42B1DA84    57 - FFT
42B1DA84    57 - FFT1
42B1DA84    29 - FUNC4
42B1DA84    29 - FUNCTION4
42B1DA84    29 - MATH4
42B1DA84    27 - FUNC
42B1DA84    27 - FUNCTION
42B1DA84    27 - MATH
42B1DA84    36 - WMEM1
42B1DA84    36 - WMEMORY1
42B1DA84    37 - WMEM2
42B1DA84    37 - WMEMORY2
42B1DA84    38 - WMEM3
42B1DA84    38 - WMEMORY3
42B1DA84    39 - WMEM4
42B1DA84    39 - WMEMORY4
42B1DA84     4 - EXTernal
42B1DA84 65535 - NONE
42B1DA84    45 - CYCLe
42B1DA84    46 - DISPlay
42B1DA84    47 - AUTO
-----------------------------------
42B1DA94     1 - NONE
-----------------------------------
42B1DAA4     0 - FORever
42B1DAA4     2 - TIME
42B1DAA4     3 - SIGMa
42B1DAA4     1 - WAVeforms
-----------------------------------
42B1DAAC     1 - CURRent
42B1DAAC     0 - DIVisions
-----------------------------------
42B1DAC4     0 - BASE
42B1DAC4     1 - PERCent
-----------------------------------
42B1DAE8     0 - SEConds
42B1DAE8     1 - DEGRees
42B1DAE8     2 - PERCent
42B1DAE8     3 - HERTz
-----------------------------------
42B1DCF4     0 - CHAN1
42B1DCF4     0 - CHANNEL1
42B1DCF4     0 - ANAL1
42B1DCF4     0 - ANALOG1
42B1DCF4     1 - CHAN2
42B1DCF4     1 - CHANNEL2
42B1DCF4     1 - ANAL2
42B1DCF4     1 - ANALOG2
42B1DCF4     2 - CHAN3
42B1DCF4     2 - CHANNEL3
42B1DCF4     2 - ANAL3
42B1DCF4     2 - ANALOG3
42B1DCF4     3 - CHAN4
42B1DCF4     3 - CHANNEL4
42B1DCF4     3 - ANAL4
42B1DCF4     3 - ANALOG4
42B1DCF4    10 - DIG0
42B1DCF4    10 - DIGITAL0
42B1DCF4    11 - DIG1
42B1DCF4    11 - DIGITAL1
42B1DCF4    12 - DIG2
42B1DCF4    12 - DIGITAL2
42B1DCF4    13 - DIG3
42B1DCF4    13 - DIGITAL3
42B1DCF4    14 - DIG4
42B1DCF4    14 - DIGITAL4
42B1DCF4    15 - DIG5
42B1DCF4    15 - DIGITAL5
42B1DCF4    16 - DIG6
42B1DCF4    16 - DIGITAL6
42B1DCF4    17 - DIG7
42B1DCF4    17 - DIGITAL7
42B1DCF4    18 - DIG8
42B1DCF4    18 - DIGITAL8
42B1DCF4    19 - DIG9
42B1DCF4    19 - DIGITAL9
42B1DCF4    20 - DIG10
42B1DCF4    20 - DIGITAL10
42B1DCF4    21 - DIG11
42B1DCF4    21 - DIGITAL11
42B1DCF4    22 - DIG12
42B1DCF4    22 - DIGITAL12
42B1DCF4    23 - DIG13
42B1DCF4    23 - DIGITAL13
42B1DCF4    24 - DIG14
42B1DCF4    24 - DIGITAL14
42B1DCF4    25 - DIG15
42B1DCF4    25 - DIGITAL15
42B1DCF4    26 - FUNC1
42B1DCF4    26 - FUNCTION1
42B1DCF4    26 - MATH1
42B1DCF4    27 - FUNC2
42B1DCF4    27 - FUNCTION2
42B1DCF4    27 - MATH2
42B1DCF4    28 - FUNC3
42B1DCF4    28 - FUNCTION3
42B1DCF4    28 - MATH3
42B1DCF4    57 - FFT
42B1DCF4    57 - FFT1
42B1DCF4    29 - FUNC4
42B1DCF4    29 - FUNCTION4
42B1DCF4    29 - MATH4
42B1DCF4    27 - FUNC
42B1DCF4    27 - FUNCTION
42B1DCF4    27 - MATH
42B1DCF4    36 - WMEM1
42B1DCF4    36 - WMEMORY1
42B1DCF4    37 - WMEM2
42B1DCF4    37 - WMEMORY2
42B1DCF4    38 - WMEM3
42B1DCF4    38 - WMEMORY3
42B1DCF4    39 - WMEM4
42B1DCF4    39 - WMEMORY4
42B1DCF4    40 - HIST
42B1DCF4    40 - HISTOGRAM
42B1DCF4    40 - HIST1
42B1DCF4    40 - HISTOGRAM1
42B1DCF4    41 - HIST2
42B1DCF4    41 - HISTOGRAM2
42B1DCF4    42 - HIST3
42B1DCF4    42 - HISTOGRAM3
42B1DCF4    43 - HIST4
42B1DCF4    43 - HISTOGRAM4
42B1DCF4    44 - CGRade
42B1DCF4 65535 - NONE
-----------------------------------
42B1DD2C     0 - OFF
42B1DD2C     1 - MANual
42B1DD2C     2 - WAVeform
42B1DD2C     5 - MEASurement
42B1DD2C     3 - BINary
42B1DD2C     4 - HEX
42B1DD2C     6 - RASTer
-----------------------------------
42B1DDD0     1 - FOPLl
42B1DDD0     2 - SOPLl
42B1DDD0     0 - FIXed
42B1DDD0     3 - EXPLicit
-----------------------------------
42B1DE54     0 - MEAS1
42B1DE54     0 - MEASUREMENT1
42B1DE54     1 - MEAS2
42B1DE54     1 - MEASUREMENT2
42B1DE54     2 - MEAS3
42B1DE54     2 - MEASUREMENT3
42B1DE54     3 - MEAS4
42B1DE54     3 - MEASUREMENT4
42B1DE54     4 - MEAS5
42B1DE54     4 - MEASUREMENT5
42B1DE54     5 - MEAS6
42B1DE54     5 - MEASUREMENT6
42B1DE54     6 - MEAS7
42B1DE54     6 - MEASUREMENT7
42B1DE54     7 - MEAS8
42B1DE54     7 - MEASUREMENT8
42B1DE54     8 - MEAS9
42B1DE54     8 - MEASUREMENT9
42B1DE54     9 - MEAS10
42B1DE54     9 - MEASUREMENT10
-----------------------------------
42B1DF90     0 - CHAN1
42B1DF90     0 - CHANNEL1
42B1DF90     0 - ANAL1
42B1DF90     0 - ANALOG1
42B1DF90     1 - CHAN2
42B1DF90     1 - CHANNEL2
42B1DF90     1 - ANAL2
42B1DF90     1 - ANALOG2
42B1DF90     2 - CHAN3
42B1DF90     2 - CHANNEL3
42B1DF90     2 - ANAL3
42B1DF90     2 - ANALOG3
42B1DF90     3 - CHAN4
42B1DF90     3 - CHANNEL4
42B1DF90     3 - ANAL4
42B1DF90     3 - ANALOG4
42B1DF90    26 - FUNC1
42B1DF90    26 - FUNCTION1
42B1DF90    26 - MATH1
42B1DF90    27 - FUNC2
42B1DF90    27 - FUNCTION2
42B1DF90    27 - MATH2
42B1DF90    28 - FUNC3
42B1DF90    28 - FUNCTION3
42B1DF90    28 - MATH3
42B1DF90    57 - FFT
42B1DF90    57 - FFT1
42B1DF90    29 - FUNC4
42B1DF90    29 - FUNCTION4
42B1DF90    29 - MATH4
42B1DF90    27 - FUNC
42B1DF90    27 - FUNCTION
42B1DF90    27 - MATH
42B1DF90    36 - WMEM1
42B1DF90    36 - WMEMORY1
42B1DF90    37 - WMEM2
42B1DF90    37 - WMEMORY2
42B1DF90    38 - WMEM3
42B1DF90    38 - WMEMORY3
42B1DF90    39 - WMEM4
42B1DF90    39 - WMEMORY4
42B1DF90    44 - CGRade
42B1DF90 65535 - NONE
-----------------------------------
42B1DFF0     0 - MEAS1
42B1DFF0     0 - MEASUREMENT1
42B1DFF0     1 - MEAS2
42B1DFF0     1 - MEASUREMENT2
42B1DFF0     2 - MEAS3
42B1DFF0     2 - MEASUREMENT3
42B1DFF0     3 - MEAS4
42B1DFF0     3 - MEASUREMENT4
42B1DFF0     4 - MEAS5
42B1DFF0     4 - MEASUREMENT5
42B1DFF0     5 - MEAS6
42B1DFF0     5 - MEASUREMENT6
42B1DFF0     6 - MEAS7
42B1DFF0     6 - MEASUREMENT7
42B1DFF0     7 - MEAS8
42B1DFF0     7 - MEASUREMENT8
42B1DFF0     8 - MEAS9
42B1DFF0     8 - MEASUREMENT9
42B1DFF0     9 - MEAS10
42B1DFF0     9 - MEASUREMENT10
42B1DFF0 65535 - NONE
-----------------------------------
42B1E010     1 - VERTical
42B1E010     0 - HORizontal
42B1E010     2 - MEASurement
-----------------------------------
42B1E028     1 - VERTical
42B1E028     0 - HORizontal
-----------------------------------
42B1E048     3 - OFF
42B1E048     1 - WAVeform
42B1E048     2 - MEASurement
-----------------------------------
42B1E060     0 - NET0
42B1E060     1 - NET1
-----------------------------------
42B1E084     1 - LANDscape
42B1E084     1 - LAN
42B1E084     0 - PORTrait
42B1E084     0 - PORTR
-----------------------------------
42B1E0A4     6 - BMP
42B1E0A4     5 - BMP8bit
42B1E0A4     7 - PNG
-----------------------------------
42B1E0C8    16 - CENTronics
42B1E0C8    16 - PRINter
42B1E0C8     3 - FLOPpy
42B1E0C8     3 - DISK
-----------------------------------
42B1E0E0     1 - TRIGger
42B1E0E0     0 - DISPlay
-----------------------------------
42B1E0F4     0 - NONE
42B1E0F4     1 - ZOOM
-----------------------------------
42B1E25C     0 - CHAN1
42B1E25C     0 - CHANNEL1
42B1E25C     0 - ANAL1
42B1E25C     0 - ANALOG1
42B1E25C     1 - CHAN2
42B1E25C     1 - CHANNEL2
42B1E25C     1 - ANAL2
42B1E25C     1 - ANALOG2
42B1E25C     2 - CHAN3
42B1E25C     2 - CHANNEL3
42B1E25C     2 - ANAL3
42B1E25C     2 - ANALOG3
42B1E25C     3 - CHAN4
42B1E25C     3 - CHANNEL4
42B1E25C     3 - ANAL4
42B1E25C     3 - ANALOG4
42B1E25C    10 - DIG0
42B1E25C    10 - DIGITAL0
42B1E25C    11 - DIG1
42B1E25C    11 - DIGITAL1
42B1E25C    12 - DIG2
42B1E25C    12 - DIGITAL2
42B1E25C    13 - DIG3
42B1E25C    13 - DIGITAL3
42B1E25C    14 - DIG4
42B1E25C    14 - DIGITAL4
42B1E25C    15 - DIG5
42B1E25C    15 - DIGITAL5
42B1E25C    16 - DIG6
42B1E25C    16 - DIGITAL6
42B1E25C    17 - DIG7
42B1E25C    17 - DIGITAL7
42B1E25C    18 - DIG8
42B1E25C    18 - DIGITAL8
42B1E25C    19 - DIG9
42B1E25C    19 - DIGITAL9
42B1E25C    20 - DIG10
42B1E25C    20 - DIGITAL10
42B1E25C    21 - DIG11
42B1E25C    21 - DIGITAL11
42B1E25C    22 - DIG12
42B1E25C    22 - DIGITAL12
42B1E25C    23 - DIG13
42B1E25C    23 - DIGITAL13
42B1E25C    24 - DIG14
42B1E25C    24 - DIGITAL14
42B1E25C    25 - DIG15
42B1E25C    25 - DIGITAL15
42B1E25C 65535 - NONE
-----------------------------------
42B1E27C     1 - VOLT
42B1E27C    12 - AMPere
42B1E27C     8 - OHMS
42B1E27C    10 - DECibel
42B1E27C    13 - WATT
42B1E27C    14 - CELSius
42B1E27C    15 - PERCent
42B1E27C    31 - INDuctance
42B1E27C    32 - CAPacitance
42B1E27C    33 - DEGRee
42B1E27C    34 - NONE
42B1E27C     0 - UNKNown
-----------------------------------
42B1E31C     0 - FREQuency
42B1E31C     1 - PERiod
42B1E31C     5 - DUTYcycle
42B1E31C     2 - PWIDth
42B1E31C     3 - NWIDth
42B1E31C    42 - VRATio
42B1E31C    20 - VAVerage
42B1E31C    29 - ACRMs
42B1E31C    30 - RISetime
42B1E31C    31 - FALLtime
42B1E31C 65535 - NONE
42B1E31C    40 - VRATio
42B1E31C    27 - ACRMs
42B1E31C    18 - VAVerage
42B1E31C    83 - TIEData
42B1E31C    84 - TIEClock
42B1E31C    85 - NPERiod
42B1E31C    86 - NCJitter
42B1E31C    87 - CTCPwidth
42B1E31C    88 - CTCNwidth
-----------------------------------
42B1E414     0 - CHAN1
42B1E414     0 - CHANNEL1
42B1E414     0 - ANAL1
42B1E414     0 - ANALOG1
42B1E414     1 - CHAN2
42B1E414     1 - CHANNEL2
42B1E414     1 - ANAL2
42B1E414     1 - ANALOG2
42B1E414     2 - CHAN3
42B1E414     2 - CHANNEL3
42B1E414     2 - ANAL3
42B1E414     2 - ANALOG3
42B1E414     3 - CHAN4
42B1E414     3 - CHANNEL4
42B1E414     3 - ANAL4
42B1E414     3 - ANALOG4
42B1E414    26 - FUNC1
42B1E414    26 - FUNCTION1
42B1E414    26 - MATH1
42B1E414    27 - FUNC2
42B1E414    27 - FUNCTION2
42B1E414    27 - MATH2
42B1E414    28 - FUNC3
42B1E414    28 - FUNCTION3
42B1E414    28 - MATH3
42B1E414    57 - FFT
42B1E414    57 - FFT1
42B1E414    29 - FUNC4
42B1E414    29 - FUNCTION4
42B1E414    29 - MATH4
42B1E414    27 - FUNC
42B1E414    27 - FUNCTION
42B1E414    27 - MATH
42B1E414    30 - BUS1
42B1E414    31 - BUS2
42B1E414 65535 - NONE
42B1E414    26 - GOFT
-----------------------------------
42B1E4AC     0 - CHAN1
42B1E4AC     0 - CHANNEL1
42B1E4AC     0 - ANAL1
42B1E4AC     0 - ANALOG1
42B1E4AC     1 - CHAN2
42B1E4AC     1 - CHANNEL2
42B1E4AC     1 - ANAL2
42B1E4AC     1 - ANALOG2
42B1E4AC     2 - CHAN3
42B1E4AC     2 - CHANNEL3
42B1E4AC     2 - ANAL3
42B1E4AC     2 - ANALOG3
42B1E4AC     3 - CHAN4
42B1E4AC     3 - CHANNEL4
42B1E4AC     3 - ANAL4
42B1E4AC     3 - ANALOG4
42B1E4AC 65535 - NONE
42B1E4AC    27 - ADD
42B1E4AC    28 - SUBTract
42B1E4AC    29 - MULTiply
-----------------------------------
42B1E4CC     0 - SRATe
42B1E4CC     1 - BSIZe
42B1E4CC     2 - RBWidth
-----------------------------------
42B1E4D4     0 - OFF
42B1E4D4     1 - SAMPle
42B1E4D4     2 - PPOSitive
42B1E4D4     3 - PNEGative
42B1E4D4     4 - AVERage
42B1E4D4     5 - NORMal
-----------------------------------
42B1E4E4     0 - DECibel
42B1E4E4     1 - VRMS
42B1E4E4     2 - RADians
42B1E4E4     3 - DEGRees
-----------------------------------
42B1E508     0 - NORMal
42B1E508     1 - AVERage
42B1E508     2 - MAXHold
42B1E508     3 - MINHold
-----------------------------------
42B1E538     4 - BARTlett
42B1E538     3 - BHARris
42B1E538     1 - FLATtop
42B1E538     2 - HANNing
42B1E538     0 - RECTangular
42B1E538     0 - NONE
-----------------------------------
42B1E55C     0 - ADD
42B1E55C     1 - SUBTract
42B1E55C     2 - MULTiply
42B1E55C    25 - PMULtiply
-----------------------------------
42B1E678     0 - ADD
42B1E678     1 - SUBTract
42B1E678     2 - MULTiply
42B1E678    25 - PMULtiply
42B1E678     3 - DIVide
42B1E678     5 - INTegrate
42B1E678     4 - DIFF
42B1E678     6 - FFT
42B1E678     6 - FFTMagnitude
42B1E678     7 - FFTPhase
42B1E678     8 - SQRT
42B1E678     9 - SQUare
42B1E678    10 - ABSolute
42B1E678    11 - LOG
42B1E678    12 - LN
42B1E678    13 - EXP
42B1E678    14 - TEN
42B1E678    15 - LOWPass
42B1E678    16 - HIGHpass
42B1E678    17 - LINear
42B1E678    20 - MAGNify
42B1E678    18 - TRENd
42B1E678    19 - MLOG
42B1E678    21 - BTIMing
42B1E678    22 - BSTate
42B1E678    23 - AVERage
42B1E678    24 - FILTer
42B1E678    26 - SMOoth
42B1E678    27 - ENVelope
42B1E678    27 - ADEMod
42B1E678    28 - CLOCk
42B1E678    29 - MAXimum
42B1E678    30 - MINimum
42B1E678    31 - PEAK
42B1E678    32 - MAXHold
42B1E678    33 - MINHold
-----------------------------------
42B1E698     0 - FREQuency
42B1E698     1 - PERiod
42B1E698     2 - TOTalize
-----------------------------------
42B1E6A8     0 - ACRMs
42B1E6A8     1 - DC
42B1E6A8     2 - DCRMs
42B1E6A8     3 - FREQuency
-----------------------------------
42B1E6FC     0 - CHAN1
42B1E6FC     0 - CHANNEL1
42B1E6FC     0 - ANAL1
42B1E6FC     0 - ANALOG1
42B1E6FC     1 - CHAN2
42B1E6FC     1 - CHANNEL2
42B1E6FC     1 - ANAL2
42B1E6FC     1 - ANALOG2
42B1E6FC     2 - CHAN3
42B1E6FC     2 - CHANNEL3
42B1E6FC     2 - ANAL3
42B1E6FC     2 - ANALOG3
42B1E6FC     3 - CHAN4
42B1E6FC     3 - CHANNEL4
42B1E6FC     3 - ANAL4
42B1E6FC     3 - ANALOG4
42B1E6FC     6 - TQEVent
42B1E6FC 65535 - NONE
-----------------------------------
42B1E714     0 - TRIGger
42B1E714     1 - PREVious
-----------------------------------
42B1E740     0 - OFF
42B1E740     1 - SBUS1
42B1E740     1 - ON
42B1E740     2 - SBUS2
42B1E740     5 - ALL
-----------------------------------
42B1E76C     0 - FULL
42B1E76C     1 - MVOLt
42B1E76C     2 - IRE
42B1E76C     3 - XLOGarithm
42B1E76C     4 - FLOGarithm
-----------------------------------
42B1E778     2 - ON
42B1E778     1 - OFF
-----------------------------------
42B1E790     0 - TEMPerature
42B1E790     1 - INTensity
-----------------------------------
42B1E7D4     0 - SUMMary
42B1E7D4     1 - CURSors
42B1E7D4     2 - MEASurements
42B1E7D4     3 - DVM
42B1E7D4     4 - NAVigate
42B1E7D4     5 - CONTrols
42B1E7D4     6 - EVENts
42B1E7D4     7 - COUNter
42B1E7D4     8 - HISTogram
-----------------------------------
42B1E7F4     0 - OPAQue
42B1E7F4     1 - INVerted
42B1E7F4     2 - TRANsparent
-----------------------------------
42B1E83C     1 - CH1
42B1E83C     2 - CH2
42B1E83C     3 - CH3
42B1E83C     4 - CH4
42B1E83C     7 - DIG
42B1E83C     5 - MATH
42B1E83C     6 - REF
42B1E83C     9 - MARKer
42B1E83C     0 - WHITe
42B1E83C     8 - RED
-----------------------------------
42B1E85C     0 - MINimum
42B1E85C     1 - INFinite
42B1E85C     2 - ADAPtive
-----------------------------------
42B1E87C     0 - SMALl
42B1E87C     1 - MEDium
42B1E87C     2 - LARGe
-----------------------------------
42B1E89C     1 - CMOS
42B1E89C     2 - ECL
42B1E89C     0 - TTL
-----------------------------------
42B1E8B4     0 - SINGleended
42B1E8B4     1 - DIFFerential
-----------------------------------
42B1E8CC     0 - FARend
42B1E8CC     1 - NEARend
-----------------------------------
42B1E8FC     0 - DHSS
42B1E8FC     1 - HHSS
42B1E8FC     2 - DLSS
42B1E8FC     3 - HLSS
42B1E8FC     4 - DFSS
42B1E8FC     5 - HFSS
-----------------------------------
42B1E970    62 - P5205
42B1E970    63 - P5210
42B1E970    64 - P6205
42B1E970    65 - P6241
42B1E970    66 - P6243
42B1E970    67 - P6245
42B1E970    68 - P6246
42B1E970    69 - P6247
42B1E970    70 - P6248
42B1E970    71 - P6249
42B1E970    72 - P6250
42B1E970    73 - P6251
42B1E970    74 - P670X
42B1E970    75 - P671X
42B1E970    76 - TCP202
-----------------------------------
42B1E9D0     1 - SEND0
42B1E9D0     2 - DIFF0
42B1E9D0     3 - SEND6
42B1E9D0     4 - DIFF6
42B1E9D0     5 - SEND12
42B1E9D0     6 - DIFF12
42B1E9D0     7 - SEND20
42B1E9D0     8 - DIFF20
42B1E9D0     9 - DSMA
42B1E9D0    10 - DSMA6
42B1E9D0     0 - NONE
-----------------------------------
42B1E9D8     0 - SINGle
42B1E9D8     1 - DIFFerential
-----------------------------------
42B1EA10     0 - X1
42B1EA10     1 - X10
42B1EA10     2 - X20
42B1EA10     4 - X100
-----------------------------------
42B1EA3C     0 - FIFTy
42B1EA3C     0 - DC50
42B1EA3C     1 - ONEMeg
42B1EA3C     2 - SEVENtyfive
42B1EA3C     3 - OTHer
-----------------------------------
42B1EA60     1 - VOLT
42B1EA60    12 - AMPere
42B1EA60    13 - WATT
42B1EA60     0 - UNKNown
-----------------------------------
42B1EAE0     0 - TRIGgers
42B1EAE0     1 - MASK
42B1EAE0     2 - WAVEgen
42B1EAE0     2 - WGEN1
42B1EAE0     3 - WGEN2
42B1EAE0     4 - NFC
42B1EAE0    14 - TSOurce
42B1EAE0    14 - SOURce
42B1EAE0     5 - OFF
-----------------------------------
42B1EB04     0 - NONE
42B1EB04     1 - ALL
42B1EB04     2 - GAIN
42B1EB04     3 - PHASe
-----------------------------------
42B1EB60     0 - SWEep
42B1EB60     1 - SINGle
-----------------------------------
42B1EB74     0 - OFF
42B1EB74     1 - LINear
-----------------------------------
42B1EBA0     0 - NORMal
42B1EBA0     1 - PEAK
42B1EBA0     2 - AVERage
42B1EBA0     3 - HRESolution
42B1EBA0     4 - REALtime
-----------------------------------
42B1EBB8     1 - AUTO
42B1EBB8     1 - MAXimum
-----------------------------------
42B1EBDC     0 - OFF
42B1EBDC     1 - OUT
42B1EBDC     2 - IN
42B1EBDC     3 - PXIE
-----------------------------------
42B1EBEC     1 - AUTO
-----------------------------------
42B1EC18     1 - RTIMe
42B1EC18     2 - MRTime
42B1EC18     1 - REALtime
42B1EC18     0 - ETIMe
42B1EC18     3 - SEGMented
-----------------------------------
42B1EC2C     0 - DISable
42B1EC2C     1 - AUTO
-----------------------------------
42B1EC44     1 - MINimum
42B1EC44     2 - MAXimum
-----------------------------------
```