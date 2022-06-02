## Known issues

 * None known. Feel free to add your own observations.

## SCPI commands

```
ABUS1:BIT0                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <0>
ABUS1:BIT1                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <1>
ABUS1:BIT2                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <2>
ABUS1:BIT3                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <3>
ABUS1:BIT4                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <4>
ABUS1:BITS                                           #0018  SET 003A42D4  GET 003A432C  P1_UInt32
ABUS1:CLEar                                          #0019  SET 003A433C
ABUS1:DISPlay                                        #0020  SET 003A4344  GET 003A4354  P1_BoolNrf
ABUS1:LABel                                          #0021  SET 003A4364  GET 003A4374  P1_String
ABUS1:MASK                                           #0022  SET 003A4384  GET 003A43A8  P1_UInt32
ABUS1:SETup                                          #0016                GET 003A42A0
ABUS2:BIT0                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <0>
ABUS2:BIT1                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <1>
ABUS2:BIT2                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <2>
ABUS2:BIT3                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <3>
ABUS2:BIT4                                           #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <4>
ABUS2:BITS                                           #0018  SET 003A42D4  GET 003A432C  P1_UInt32
ABUS2:CLEar                                          #0019  SET 003A433C
ABUS2:DISPlay                                        #0020  SET 003A4344  GET 003A4354  P1_BoolNrf
ABUS2:LABel                                          #0021  SET 003A4364  GET 003A4374  P1_String
ABUS2:MASK                                           #0022  SET 003A4384  GET 003A43A8  P1_UInt32
ABUS2:SETup                                          #0016                GET 003A42A0
ABUS:BIT0                                            #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <0>
ABUS:BIT1                                            #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <1>
ABUS:BIT2                                            #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <2>
ABUS:BIT3                                            #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <3>
ABUS:BIT4                                            #0017  SET 003A42B4  GET 003A42C4  P1_BoolNrf   <4>
ABUS:BITS                                            #0018  SET 003A42D4  GET 003A432C  P1_UInt32
ABUS:CLEar                                           #0019  SET 003A433C
ABUS:DISPlay                                         #0020  SET 003A4344  GET 003A4354  P1_BoolNrf
ABUS:LABel                                           #0021  SET 003A4364  GET 003A4374  P1_String
ABUS:MASK                                            #0022  SET 003A4384  GET 003A43A8  P1_UInt32
ABUS:SETup                                           #0016                GET 003A42A0
ACQuire:AALias                                       #0034                GET 003A462C
ACQuire:AMSRate                                      #0039  SET 003A47AC                P0_008A41A0
ACQuire:AVERage                                      #0227  SET 003A7728  GET 003A7734  P1_BoolNrf
ACQuire:COMPlete                                     #0024  SET 003A43E4  GET 003A4404  P0_008A1D90
ACQuire:COUNt                                        #0025  SET 003A4428  GET 003A444C  P0_008A1D90
ACQuire:DAALias                                      #0033  SET 003A45E0  GET 003A4604  P0_008A1DA8
ACQuire:MODE                                         #0026  SET 003A4460  GET 003A446C  P0_008A1DBC
ACQuire:MODe                                         #0723  SET 003AF2E8  GET 003AF2F4  P0_008A5080
ACQuire:NUMACq                                       #0724                GET 003AF300
ACQuire:NUMAVg                                       #0725  SET 003AF30C  GET 003AF318  P0_008A1D90
ACQuire:NUMEnv                                       #0726  SET 003AF324  GET 003AF330  P0_008A1D90
ACQuire:POINts                                       #0027  SET 003A4488  GET 003A44AC  P0_008A1DE0
ACQuire:RLENgth                                      #0036  SET 003A46D4  GET 003A46F8  P0_008A1D90
ACQuire:RLENgth:AUTO                                 #0037  SET 003A471C  GET 003A4740  P1_BoolNrf
ACQuire:RSIGnal                                      #0035  SET 003A4674  GET 003A46B8  P0_008A1DF0
ACQuire:SEGMented:ANALyze                            #0031  SET 003A4584
ACQuire:SEGMented:COUNt                              #0029  SET 003A4504  GET 003A4528  P0_008A1D90
ACQuire:SEGMented:INDex                              #0030  SET 003A454C  GET 003A4570  P0_008A1D90
ACQuire:SEGMented:MODE                               #0032  SET 003A4598  GET 003A45BC  P0_008A1E54
ACQuire:SETup                                        #0023                GET 003A43CC
ACQuire:SRATe                                        #0038  SET 003A4764  GET 003A4788  P0_008A1E10
ACQuire:STATe                                        #0727  SET 003AF33C  GET 003AF35C  P0_008A50C4
ACQuire:STOPAfter                                    #0728  SET 003AF368  GET 003AF374  P0_008A50AC
ACQuire:TYPE                                         #0028  SET 003A44C0  GET 003A44E0  P0_008A1E28
ACTivity                                             #0297  SET 003A8C74  GET 003A8C78
AER                                                  #0274                GET 003A8600
AUTOSet                                              #0729  SET 003AF380                P0_008A50E8
AUToscale                                            #0275  SET 003A8610                P0_008A2E94
AUToscale:ACQUIREMODE                                #0277  SET 003A8708  GET 003A872C  P0_008A2FE4
AUToscale:AMODE                                      #0277  SET 003A8708  GET 003A872C  P0_008A2FE4
AUToscale:CHANnels                                   #0276  SET 003A86C0  GET 003A86E4  P0_008A2FF8
AUToscale:FDEBug                                     #0278  SET 003A8750  GET 003A8774  P1_BoolNrf
BLANk                                                #0298  SET 003A8C88                P0_008A31FC
BUS1:BIT0                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <0>
BUS1:BIT1                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <1>
BUS1:BIT10                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <10>
BUS1:BIT11                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <11>
BUS1:BIT12                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <12>
BUS1:BIT13                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <13>
BUS1:BIT14                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <14>
BUS1:BIT15                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <15>
BUS1:BIT2                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <2>
BUS1:BIT3                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <3>
BUS1:BIT4                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <4>
BUS1:BIT5                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <5>
BUS1:BIT6                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <6>
BUS1:BIT7                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <7>
BUS1:BIT8                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <8>
BUS1:BIT9                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <9>
BUS1:BITS                                            #0098  SET 003A5358  GET 003A53B0  P1_UInt32
BUS1:CLEar                                           #0099  SET 003A53C0
BUS1:DIG0                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <0>
BUS1:DIG1                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <1>
BUS1:DIG10                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <10>
BUS1:DIG11                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <11>
BUS1:DIG12                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <12>
BUS1:DIG13                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <13>
BUS1:DIG14                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <14>
BUS1:DIG15                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <15>
BUS1:DIG2                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <2>
BUS1:DIG3                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <3>
BUS1:DIG4                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <4>
BUS1:DIG5                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <5>
BUS1:DIG6                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <6>
BUS1:DIG7                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <7>
BUS1:DIG8                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <8>
BUS1:DIG9                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <9>
BUS1:DIGITAL0                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <0>
BUS1:DIGITAL1                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <1>
BUS1:DIGITAL10                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <10>
BUS1:DIGITAL11                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <11>
BUS1:DIGITAL12                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <12>
BUS1:DIGITAL13                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <13>
BUS1:DIGITAL14                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <14>
BUS1:DIGITAL15                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <15>
BUS1:DIGITAL2                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <2>
BUS1:DIGITAL3                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <3>
BUS1:DIGITAL4                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <4>
BUS1:DIGITAL5                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <5>
BUS1:DIGITAL6                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <6>
BUS1:DIGITAL7                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <7>
BUS1:DIGITAL8                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <8>
BUS1:DIGITAL9                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <9>
BUS1:DISPlay                                         #0100  SET 003A53C8  GET 003A53D8  P1_BoolNrf
BUS1:LABel                                           #0101  SET 003A53E8  GET 003A53F8  P1_String
BUS1:MASK                                            #0102  SET 003A5408  GET 003A542C  P1_UInt32
BUS1:SETup                                           #0096                GET 003A5324
BUS2:BIT0                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <0>
BUS2:BIT1                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <1>
BUS2:BIT10                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <10>
BUS2:BIT11                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <11>
BUS2:BIT12                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <12>
BUS2:BIT13                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <13>
BUS2:BIT14                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <14>
BUS2:BIT15                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <15>
BUS2:BIT2                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <2>
BUS2:BIT3                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <3>
BUS2:BIT4                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <4>
BUS2:BIT5                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <5>
BUS2:BIT6                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <6>
BUS2:BIT7                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <7>
BUS2:BIT8                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <8>
BUS2:BIT9                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <9>
BUS2:BITS                                            #0098  SET 003A5358  GET 003A53B0  P1_UInt32
BUS2:CLEar                                           #0099  SET 003A53C0
BUS2:DIG0                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <0>
BUS2:DIG1                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <1>
BUS2:DIG10                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <10>
BUS2:DIG11                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <11>
BUS2:DIG12                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <12>
BUS2:DIG13                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <13>
BUS2:DIG14                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <14>
BUS2:DIG15                                           #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <15>
BUS2:DIG2                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <2>
BUS2:DIG3                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <3>
BUS2:DIG4                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <4>
BUS2:DIG5                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <5>
BUS2:DIG6                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <6>
BUS2:DIG7                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <7>
BUS2:DIG8                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <8>
BUS2:DIG9                                            #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <9>
BUS2:DIGITAL0                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <0>
BUS2:DIGITAL1                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <1>
BUS2:DIGITAL10                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <10>
BUS2:DIGITAL11                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <11>
BUS2:DIGITAL12                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <12>
BUS2:DIGITAL13                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <13>
BUS2:DIGITAL14                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <14>
BUS2:DIGITAL15                                       #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <15>
BUS2:DIGITAL2                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <2>
BUS2:DIGITAL3                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <3>
BUS2:DIGITAL4                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <4>
BUS2:DIGITAL5                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <5>
BUS2:DIGITAL6                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <6>
BUS2:DIGITAL7                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <7>
BUS2:DIGITAL8                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <8>
BUS2:DIGITAL9                                        #0097  SET 003A5338  GET 003A5348  P1_BoolNrf   <9>
BUS2:DISPlay                                         #0100  SET 003A53C8  GET 003A53D8  P1_BoolNrf
BUS2:LABel                                           #0101  SET 003A53E8  GET 003A53F8  P1_String
BUS2:MASK                                            #0102  SET 003A5408  GET 003A542C  P1_UInt32
BUS2:SETup                                           #0096                GET 003A5324
CALibrate:DATE                                       #0055                GET 003A4B98
CALibrate:EFBits                                     #0063                GET 003A4CC4
CALibrate:LABel                                      #0059  SET 003A4C10  GET 003A4C1C  P1_String
CALibrate:OUTPut                                     #0062  SET 003A4C78  GET 003A4CB8  P0_008A1EF4
CALibrate:PROTected                                  #0058                GET 003A4C04
CALibrate:STARt                                      #0056  SET 003A4BBC  GET 003A4BE0
CALibrate:STATus                                     #0057                GET 003A4BF4
CALibrate:TEMPerature                                #0060                GET 003A4C28
CALibrate:TIME                                       #0061                GET 003A4C34
CDISplay                                             #0104  SET 003A5460
CH1:BANdwidth                                        #0811  SET 003AFADC  GET 003AFAEC  P0_008A5528
CH1:CONTROl                                          #0821  SET 003AFBF8  GET 003AFC08  P0_008A4FC8
CH1:COUPling                                         #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CH1:DESKew                                           #0812  SET 003AFAFC  GET 003AFB0C  P0_008A1D90
CH1:DISPlay                                          #0810                GET 003AFACC
CH1:ID                                               #0813                GET 003AFB1C
CH1:IMPedance                                        #0073  SET 003A4E48  GET 003A4E6C  P0_008A5590
CH1:INVert                                           #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CH1:OFFSet                                           #0814  SET 003AFB2C  GET 003AFB3C  P0_008A1D90
CH1:POSition                                         #0815  SET 003AFB4C  GET 003AFB5C  P0_008A1D90
CH1:PRObe                                            #0816  SET 003AFB6C  GET 003AFB7C  P0_008A1F68
CH1:SCA                                              #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH1:SCAL                                             #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH1:SCALE                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH1:VOLts                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH1:YUNit                                            #0818  SET 003AFBAC  GET 003AFBBC  P0_008A5578
CH2:BANdwidth                                        #0811  SET 003AFADC  GET 003AFAEC  P0_008A5528
CH2:CONTROl                                          #0821  SET 003AFBF8  GET 003AFC08  P0_008A4FC8
CH2:COUPling                                         #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CH2:DESKew                                           #0812  SET 003AFAFC  GET 003AFB0C  P0_008A1D90
CH2:DISPlay                                          #0810                GET 003AFACC
CH2:ID                                               #0813                GET 003AFB1C
CH2:IMPedance                                        #0073  SET 003A4E48  GET 003A4E6C  P0_008A5590
CH2:INVert                                           #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CH2:OFFSet                                           #0814  SET 003AFB2C  GET 003AFB3C  P0_008A1D90
CH2:POSition                                         #0815  SET 003AFB4C  GET 003AFB5C  P0_008A1D90
CH2:PRObe                                            #0816  SET 003AFB6C  GET 003AFB7C  P0_008A1F68
CH2:SCA                                              #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH2:SCAL                                             #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH2:SCALE                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH2:VOLts                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH2:YUNit                                            #0818  SET 003AFBAC  GET 003AFBBC  P0_008A5578
CH3:BANdwidth                                        #0811  SET 003AFADC  GET 003AFAEC  P0_008A5528
CH3:CONTROl                                          #0821  SET 003AFBF8  GET 003AFC08  P0_008A4FC8
CH3:COUPling                                         #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CH3:DESKew                                           #0812  SET 003AFAFC  GET 003AFB0C  P0_008A1D90
CH3:DISPlay                                          #0810                GET 003AFACC
CH3:ID                                               #0813                GET 003AFB1C
CH3:IMPedance                                        #0073  SET 003A4E48  GET 003A4E6C  P0_008A5590
CH3:INVert                                           #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CH3:OFFSet                                           #0814  SET 003AFB2C  GET 003AFB3C  P0_008A1D90
CH3:POSition                                         #0815  SET 003AFB4C  GET 003AFB5C  P0_008A1D90
CH3:PRObe                                            #0816  SET 003AFB6C  GET 003AFB7C  P0_008A1F68
CH3:SCA                                              #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH3:SCAL                                             #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH3:SCALE                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH3:VOLts                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH3:YUNit                                            #0818  SET 003AFBAC  GET 003AFBBC  P0_008A5578
CH4:BANdwidth                                        #0811  SET 003AFADC  GET 003AFAEC  P0_008A5528
CH4:CONTROl                                          #0821  SET 003AFBF8  GET 003AFC08  P0_008A4FC8
CH4:COUPling                                         #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CH4:DESKew                                           #0812  SET 003AFAFC  GET 003AFB0C  P0_008A1D90
CH4:DISPlay                                          #0810                GET 003AFACC
CH4:ID                                               #0813                GET 003AFB1C
CH4:IMPedance                                        #0073  SET 003A4E48  GET 003A4E6C  P0_008A5590
CH4:INVert                                           #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CH4:OFFSet                                           #0814  SET 003AFB2C  GET 003AFB3C  P0_008A1D90
CH4:POSition                                         #0815  SET 003AFB4C  GET 003AFB5C  P0_008A1D90
CH4:PRObe                                            #0816  SET 003AFB6C  GET 003AFB7C  P0_008A1F68
CH4:SCA                                              #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH4:SCAL                                             #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH4:SCALE                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH4:VOLts                                            #0817  SET 003AFB8C  GET 003AFB9C  P0_008A1D90
CH4:YUNit                                            #0818  SET 003AFBAC  GET 003AFBBC  P0_008A5578
CHAN1:BANDwidth                                      #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHAN1:BWLimit                                        #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHAN1:COUPling                                       #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHAN1:DISPlay                                        #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHAN1:IMPedance                                      #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN1:INPut                                          #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN1:INVert                                         #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHAN1:LABel                                          #0082  SET 003A5070  GET 003A5080  P1_String
CHAN1:OFFSet                                         #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHAN1:PROBe                                          #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHAN1:PROBe:HEAD:TYPE                                #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHAN1:PROBe:ID                                       #0076                GET 003A4F30
CHAN1:PROBe:MMODel                                   #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHAN1:PROBe:SERial                                   #0081                GET 003A5060
CHAN1:PROBe:SKEW                                     #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHAN1:PROBe:STYPe                                    #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHAN1:PROTection                                     #0086                GET 003A5168
CHAN1:PROTection:CLEar                               #0087  SET 003A5188
CHAN1:RANGe                                          #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHAN1:SCALe                                          #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHAN1:SETup                                          #0068                GET 003A4D14
CHAN1:UNITs                                          #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHAN1:VERNier                                        #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHAN2:BANDwidth                                      #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHAN2:BWLimit                                        #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHAN2:COUPling                                       #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHAN2:DISPlay                                        #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHAN2:IMPedance                                      #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN2:INPut                                          #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN2:INVert                                         #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHAN2:LABel                                          #0082  SET 003A5070  GET 003A5080  P1_String
CHAN2:OFFSet                                         #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHAN2:PROBe                                          #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHAN2:PROBe:HEAD:TYPE                                #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHAN2:PROBe:ID                                       #0076                GET 003A4F30
CHAN2:PROBe:MMODel                                   #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHAN2:PROBe:SERial                                   #0081                GET 003A5060
CHAN2:PROBe:SKEW                                     #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHAN2:PROBe:STYPe                                    #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHAN2:PROTection                                     #0086                GET 003A5168
CHAN2:PROTection:CLEar                               #0087  SET 003A5188
CHAN2:RANGe                                          #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHAN2:SCALe                                          #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHAN2:SETup                                          #0068                GET 003A4D14
CHAN2:UNITs                                          #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHAN2:VERNier                                        #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHAN3:BANDwidth                                      #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHAN3:BWLimit                                        #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHAN3:COUPling                                       #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHAN3:DISPlay                                        #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHAN3:IMPedance                                      #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN3:INPut                                          #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN3:INVert                                         #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHAN3:LABel                                          #0082  SET 003A5070  GET 003A5080  P1_String
CHAN3:OFFSet                                         #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHAN3:PROBe                                          #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHAN3:PROBe:HEAD:TYPE                                #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHAN3:PROBe:ID                                       #0076                GET 003A4F30
CHAN3:PROBe:MMODel                                   #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHAN3:PROBe:SERial                                   #0081                GET 003A5060
CHAN3:PROBe:SKEW                                     #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHAN3:PROBe:STYPe                                    #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHAN3:PROTection                                     #0086                GET 003A5168
CHAN3:PROTection:CLEar                               #0087  SET 003A5188
CHAN3:RANGe                                          #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHAN3:SCALe                                          #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHAN3:SETup                                          #0068                GET 003A4D14
CHAN3:UNITs                                          #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHAN3:VERNier                                        #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHAN4:BANDwidth                                      #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHAN4:BWLimit                                        #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHAN4:COUPling                                       #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHAN4:DISPlay                                        #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHAN4:IMPedance                                      #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN4:INPut                                          #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHAN4:INVert                                         #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHAN4:LABel                                          #0082  SET 003A5070  GET 003A5080  P1_String
CHAN4:OFFSet                                         #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHAN4:PROBe                                          #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHAN4:PROBe:HEAD:TYPE                                #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHAN4:PROBe:ID                                       #0076                GET 003A4F30
CHAN4:PROBe:MMODel                                   #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHAN4:PROBe:SERial                                   #0081                GET 003A5060
CHAN4:PROBe:SKEW                                     #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHAN4:PROBe:STYPe                                    #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHAN4:PROTection                                     #0086                GET 003A5168
CHAN4:PROTection:CLEar                               #0087  SET 003A5188
CHAN4:RANGe                                          #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHAN4:SCALe                                          #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHAN4:SETup                                          #0068                GET 003A4D14
CHAN4:UNITs                                          #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHAN4:VERNier                                        #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHANNEL1:BANDwidth                                   #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHANNEL1:BWLimit                                     #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHANNEL1:COUPling                                    #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHANNEL1:DISPlay                                     #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHANNEL1:IMPedance                                   #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL1:INPut                                       #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL1:INVert                                      #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHANNEL1:LABel                                       #0082  SET 003A5070  GET 003A5080  P1_String
CHANNEL1:OFFSet                                      #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHANNEL1:PROBe                                       #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHANNEL1:PROBe:HEAD:TYPE                             #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHANNEL1:PROBe:ID                                    #0076                GET 003A4F30
CHANNEL1:PROBe:MMODel                                #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHANNEL1:PROBe:SERial                                #0081                GET 003A5060
CHANNEL1:PROBe:SKEW                                  #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHANNEL1:PROBe:STYPe                                 #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHANNEL1:PROTection                                  #0086                GET 003A5168
CHANNEL1:PROTection:CLEar                            #0087  SET 003A5188
CHANNEL1:RANGe                                       #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHANNEL1:SCALe                                       #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHANNEL1:SETup                                       #0068                GET 003A4D14
CHANNEL1:UNITs                                       #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHANNEL1:VERNier                                     #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHANNEL2:BANDwidth                                   #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHANNEL2:BWLimit                                     #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHANNEL2:COUPling                                    #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHANNEL2:DISPlay                                     #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHANNEL2:IMPedance                                   #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL2:INPut                                       #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL2:INVert                                      #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHANNEL2:LABel                                       #0082  SET 003A5070  GET 003A5080  P1_String
CHANNEL2:OFFSet                                      #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHANNEL2:PROBe                                       #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHANNEL2:PROBe:HEAD:TYPE                             #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHANNEL2:PROBe:ID                                    #0076                GET 003A4F30
CHANNEL2:PROBe:MMODel                                #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHANNEL2:PROBe:SERial                                #0081                GET 003A5060
CHANNEL2:PROBe:SKEW                                  #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHANNEL2:PROBe:STYPe                                 #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHANNEL2:PROTection                                  #0086                GET 003A5168
CHANNEL2:PROTection:CLEar                            #0087  SET 003A5188
CHANNEL2:RANGe                                       #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHANNEL2:SCALe                                       #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHANNEL2:SETup                                       #0068                GET 003A4D14
CHANNEL2:UNITs                                       #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHANNEL2:VERNier                                     #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHANNEL3:BANDwidth                                   #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHANNEL3:BWLimit                                     #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHANNEL3:COUPling                                    #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHANNEL3:DISPlay                                     #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHANNEL3:IMPedance                                   #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL3:INPut                                       #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL3:INVert                                      #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHANNEL3:LABel                                       #0082  SET 003A5070  GET 003A5080  P1_String
CHANNEL3:OFFSet                                      #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHANNEL3:PROBe                                       #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHANNEL3:PROBe:HEAD:TYPE                             #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHANNEL3:PROBe:ID                                    #0076                GET 003A4F30
CHANNEL3:PROBe:MMODel                                #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHANNEL3:PROBe:SERial                                #0081                GET 003A5060
CHANNEL3:PROBe:SKEW                                  #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHANNEL3:PROBe:STYPe                                 #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHANNEL3:PROTection                                  #0086                GET 003A5168
CHANNEL3:PROTection:CLEar                            #0087  SET 003A5188
CHANNEL3:RANGe                                       #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHANNEL3:SCALe                                       #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHANNEL3:SETup                                       #0068                GET 003A4D14
CHANNEL3:UNITs                                       #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHANNEL3:VERNier                                     #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CHANNEL4:BANDwidth                                   #0088  SET 003A5198  GET 003A51A8  P1_Float32
CHANNEL4:BWLimit                                     #0071  SET 003A4DB8  GET 003A4DDC  P1_BoolNrf
CHANNEL4:COUPling                                    #0072  SET 003A4E00  GET 003A4E24  P0_008A5558
CHANNEL4:DISPlay                                     #0074  SET 003A4E90  GET 003A4EB4  P1_BoolNrf
CHANNEL4:IMPedance                                   #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL4:INPut                                       #0073  SET 003A4E48  GET 003A4E6C  P0_008A1F3C
CHANNEL4:INVert                                      #0083  SET 003A50A0  GET 003A50C4  P1_BoolNrf
CHANNEL4:LABel                                       #0082  SET 003A5070  GET 003A5080  P1_String
CHANNEL4:OFFSet                                      #0070  SET 003A4D70  GET 003A4D94  P1_Float64
CHANNEL4:PROBe                                       #0075  SET 003A4EC8  GET 003A4F1C  P0_008A1F68
CHANNEL4:PROBe:HEAD:TYPE                             #0079  SET 003A4FE0  GET 003A5004  P0_008A1FB4
CHANNEL4:PROBe:ID                                    #0076                GET 003A4F30
CHANNEL4:PROBe:MMODel                                #0080  SET 003A5028  GET 003A504C  P0_008A2008
CHANNEL4:PROBe:SERial                                #0081                GET 003A5060
CHANNEL4:PROBe:SKEW                                  #0077  SET 003A4F50  GET 003A4F74  P1_Float64
CHANNEL4:PROBe:STYPe                                 #0078  SET 003A4F98  GET 003A4FBC  P0_008A1FA0
CHANNEL4:PROTection                                  #0086                GET 003A5168
CHANNEL4:PROTection:CLEar                            #0087  SET 003A5188
CHANNEL4:RANGe                                       #0069  SET 003A4D28  GET 003A4D4C  P1_Float64
CHANNEL4:SCALe                                       #0084  SET 003A50E8  GET 003A510C  P1_Float64
CHANNEL4:SETup                                       #0068                GET 003A4D14
CHANNEL4:UNITs                                       #0085  SET 003A5130  GET 003A5154  P0_008A1F18
CHANNEL4:VERNier                                     #0089  SET 003A51E0  GET 003A5204  P1_BoolNrf
CLEARMenu                                            #0761  SET 003AF658
CLS                                                  #0000  SET 003A41A0
CURSor:FUNCtion                                      #0862  SET 003AFF90  GET 003AFF9C  P0_008A56A4
CURSor:HBArs:DELTa                                   #0864                GET 003AFFC0
CURSor:HBArs:POSITION1                               #0865  SET 003AFFCC  GET 003AFFD8  P0_008A1D90
CURSor:HBArs:POSITION2                               #0866  SET 003AFFE4  GET 003AFFF0  P0_008A1D90
CURSor:HBArs:SELect                                  #0867  SET 003AFFFC  GET 003B0008  P0_008A56D4
CURSor:MODe                                          #0863  SET 003AFFA8  GET 003AFFB4  P0_008A56EC
CURSor:VBArs:DELTa                                   #0870                GET 003B002C
CURSor:VBArs:HDELTa                                  #0869                GET 003B002C
CURSor:VBArs:POSITION1                               #0871  SET 003B0038  GET 003B0044  P0_008A1D90
CURSor:VBArs:POSITION2                               #0872  SET 003B0050  GET 003B005C  P0_008A1D90
CURSor:VBArs:SELect                                  #0868  SET 003B0014  GET 003B0020  P0_008A56D4
CURVe                                                #0833                GET 003AFD30
DATE                                                 #0722                GET 003AF2DC
DATa:ENCdg                                           #0838  SET 003AFD88  GET 003AFD94  P0_008A5678
DATa:SOUrce                                          #0835  SET 003AF1A4  GET 003AF1B0  P0_008A4FC8
DATa:STARt                                           #0836  SET 003AFD58  GET 003AFD64  P0_008A1D90
DATa:STOP                                            #0837  SET 003AFD70  GET 003AFD7C  P0_008A1D90
DATa:WIDth                                           #0834  SET 003AFD40  GET 003AFD4C  P0_008A1D90
DEBug:COMMand                                        #0879  SET 003B00E4                P1_String
DEBug:QUERy                                          #0880                GET 003B00F0
DEMO                                                 #0881                GET 003B0104
DEMO:CLKrate                                         #0883  SET 003B0140  GET 003B0164  P0_008A1D90
DEMO:FUNCtion                                        #0885  SET 003B01F4  GET 003B0238  P0_008A4A88
DEMO:FUNCtion:PHASe:PHASe                            #0886  SET 003B0278  GET 003B02BC  P1_Float32
DEMO:GLITch                                          #0884  SET 003B0188  GET 003B01AC  P0_008A1D90
DEMO:OUTPut                                          #0882  SET 003B0118  GET 003B0124  P1_BoolNrf
DIG                                                  #0279  SET 003A8788                P0_008A3050
DIG0:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG0:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG0:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG0:SETup                                           #0090                GET 003A5218
DIG0:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG0:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG10:DISPlay                                        #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG10:LABel                                          #0092  SET 003A524C  GET 003A525C  P1_String
DIG10:POSition                                       #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG10:SETup                                          #0090                GET 003A5218
DIG10:SIZE                                           #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG10:THReshold                                      #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG11:DISPlay                                        #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG11:LABel                                          #0092  SET 003A524C  GET 003A525C  P1_String
DIG11:POSition                                       #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG11:SETup                                          #0090                GET 003A5218
DIG11:SIZE                                           #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG11:THReshold                                      #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG12:DISPlay                                        #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG12:LABel                                          #0092  SET 003A524C  GET 003A525C  P1_String
DIG12:POSition                                       #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG12:SETup                                          #0090                GET 003A5218
DIG12:SIZE                                           #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG12:THReshold                                      #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG13:DISPlay                                        #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG13:LABel                                          #0092  SET 003A524C  GET 003A525C  P1_String
DIG13:POSition                                       #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG13:SETup                                          #0090                GET 003A5218
DIG13:SIZE                                           #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG13:THReshold                                      #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG14:DISPlay                                        #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG14:LABel                                          #0092  SET 003A524C  GET 003A525C  P1_String
DIG14:POSition                                       #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG14:SETup                                          #0090                GET 003A5218
DIG14:SIZE                                           #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG14:THReshold                                      #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG15:DISPlay                                        #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG15:LABel                                          #0092  SET 003A524C  GET 003A525C  P1_String
DIG15:POSition                                       #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG15:SETup                                          #0090                GET 003A5218
DIG15:SIZE                                           #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG15:THReshold                                      #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG1:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG1:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG1:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG1:SETup                                           #0090                GET 003A5218
DIG1:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG1:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG2:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG2:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG2:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG2:SETup                                           #0090                GET 003A5218
DIG2:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG2:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG3:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG3:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG3:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG3:SETup                                           #0090                GET 003A5218
DIG3:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG3:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG4:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG4:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG4:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG4:SETup                                           #0090                GET 003A5218
DIG4:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG4:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG5:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG5:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG5:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG5:SETup                                           #0090                GET 003A5218
DIG5:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG5:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG6:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG6:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG6:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG6:SETup                                           #0090                GET 003A5218
DIG6:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG6:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG7:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG7:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG7:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG7:SETup                                           #0090                GET 003A5218
DIG7:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG7:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG8:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG8:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG8:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG8:SETup                                           #0090                GET 003A5218
DIG8:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG8:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIG9:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIG9:LABel                                           #0092  SET 003A524C  GET 003A525C  P1_String
DIG9:POSition                                        #0093  SET 003A526C  GET 003A527C  P1_Int16
DIG9:SETup                                           #0090                GET 003A5218
DIG9:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIG9:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL0:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL0:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL0:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL0:SETup                                       #0090                GET 003A5218
DIGITAL0:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL0:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL10:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL10:LABel                                      #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL10:POSition                                   #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL10:SETup                                      #0090                GET 003A5218
DIGITAL10:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL10:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL11:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL11:LABel                                      #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL11:POSition                                   #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL11:SETup                                      #0090                GET 003A5218
DIGITAL11:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL11:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL12:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL12:LABel                                      #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL12:POSition                                   #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL12:SETup                                      #0090                GET 003A5218
DIGITAL12:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL12:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL13:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL13:LABel                                      #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL13:POSition                                   #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL13:SETup                                      #0090                GET 003A5218
DIGITAL13:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL13:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL14:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL14:LABel                                      #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL14:POSition                                   #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL14:SETup                                      #0090                GET 003A5218
DIGITAL14:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL14:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL15:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL15:LABel                                      #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL15:POSition                                   #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL15:SETup                                      #0090                GET 003A5218
DIGITAL15:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL15:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL1:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL1:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL1:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL1:SETup                                       #0090                GET 003A5218
DIGITAL1:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL1:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL2:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL2:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL2:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL2:SETup                                       #0090                GET 003A5218
DIGITAL2:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL2:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL3:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL3:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL3:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL3:SETup                                       #0090                GET 003A5218
DIGITAL3:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL3:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL4:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL4:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL4:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL4:SETup                                       #0090                GET 003A5218
DIGITAL4:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL4:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL5:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL5:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL5:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL5:SETup                                       #0090                GET 003A5218
DIGITAL5:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL5:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL6:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL6:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL6:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL6:SETup                                       #0090                GET 003A5218
DIGITAL6:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL6:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL7:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL7:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL7:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL7:SETup                                       #0090                GET 003A5218
DIGITAL7:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL7:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL8:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL8:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL8:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL8:SETup                                       #0090                GET 003A5218
DIGITAL8:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL8:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITAL9:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
DIGITAL9:LABel                                       #0092  SET 003A524C  GET 003A525C  P1_String
DIGITAL9:POSition                                    #0093  SET 003A526C  GET 003A527C  P1_Int16
DIGITAL9:SETup                                       #0090                GET 003A5218
DIGITAL9:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
DIGITAL9:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
DIGITIZE                                             #0279  SET 003A8788                P0_008A3050
DISPlay:ANNotation                                   #0116  SET 003A56CC  GET 003A56F0  P1_BoolNrf
DISPlay:ANNotation:BACKground                        #0119  SET 003A5774  GET 003A5798  P0_008A2110
DISPlay:ANNotation:COLor                             #0118  SET 003A572C  GET 003A5750  P0_008A20C8
DISPlay:ANNotation:TEXT                              #0117  SET 003A5704  GET 003A5710  P1_String
DISPlay:CLEar                                        #0104  SET 003A5460
DISPlay:CONNect                                      #0108  SET 003A5518  GET 003A553C  P1_BoolNrf
DISPlay:DATA                                         #0109                GET 003A5550
DISPlay:HEADer                                       #0112                GET 003A55FC
DISPlay:INT:WAV                                      #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INT:WAVE                                     #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INT:WAVEFORM                                 #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INTENSIT:WAV                                 #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INTENSIT:WAVE                                #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INTENSIT:WAVEFORM                            #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INTENSITY:WAV                                #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INTENSITY:WAVE                               #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:INTENSITY:WAVEFORM                           #0110  SET 003A5598  GET 003A55BC  P0_008A1D90
DISPlay:LABList                                      #0106  SET 003A54B8  GET 003A54BC  P1_FileDef
DISPlay:LABel                                        #0105  SET 003A5480  GET 003A54A4  P1_BoolNrf
DISPlay:LLISt                                        #0106  SET 003A54B8  GET 003A54BC  P1_FileDef
DISPlay:MENU                                         #0560  SET 003AD270                P0_008A3E4C
DISPlay:MENU:TIMeout                                 #0111  SET 003A55D0  GET 003A55F0  P0_008A2130
DISPlay:PERSistence                                  #0107  SET 003A54C0  GET 003A54FC  P0_008A20B0
DISPlay:SETup                                        #0103                GET 003A543C
DISPlay:TRANsparent                                  #0120  SET 003A57BC  GET 003A57E0  P1_BoolNrf
DISPlay:VECTors                                      #0108  SET 003A5518  GET 003A553C  P1_BoolNrf
DISplay:INTENSITy:BACKLight                          #0877  SET 003B00B4  GET 003B00C0  P0_008A5704
DISplay:INTENSITy:WAVEform                           #0878  SET 003B00CC  GET 003B00D8  P1_Int32
DISplay:PERSistence                                  #0875  SET 003B0084  GET 003B00A4  P0_008A5724
DISplay:PERSistence:CLEAR                            #0876  SET 003B00B0
DVM:ARANge                                           #0124  SET 003A59B4  GET 003A59F8  P1_BoolNrf
DVM:CURRent                                          #0125                GET 003A5A04
DVM:ENABle                                           #0121  SET 003A5828  GET 003A586C  P1_BoolNrf
DVM:FREQuency                                        #0126                GET 003A5A10
DVM:MODE                                             #0123  SET 003A5930  GET 003A5974  P0_008A218C
DVM:SOURce                                           #0122  SET 003A58AC  GET 003A58F0  P0_008A4DAC
ESE                                                  #0001  SET 003A41A4  GET 003A41B4  P1_Int32
ESR                                                  #0002                GET 003A41C4
EVMsg                                                #0517                GET 003ACC64
EXTernal:BWLimit                                     #0128  SET 003A5A48  GET 003A5A54  P1_BoolNrf
EXTernal:DISPlay                                     #0132  SET 003A5B48  GET 003A5B6C  P1_BoolNrf
EXTernal:LABel                                       #0130  SET 003A5AB8  GET 003A5ADC  P1_String
EXTernal:LEVel                                       #0133  SET 003A5B90  GET 003A5BB4  P1_Float64
EXTernal:POSition                                    #0134  SET 003A5BD8  GET 003A5BFC  P1_Float64
EXTernal:PROBe                                       #0129  SET 003A5A60  GET 003A5A94  P0_008A1F68
EXTernal:RANGe                                       #0131  SET 003A5B00  GET 003A5B24  P1_Float64
EXTernal:SETup                                       #0127                GET 003A5A30
EXTernal:UNITs                                       #0135  SET 003A5C20  GET 003A5C44  P0_008A1F18
FFT                                                  #0136                GET 003A5C58               <2>
FFT:AUToscale                                        #0144  SET 003A5E3C
FFT:BUS:CLOCk                                        #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FFT:BUS:SLOPe                                        #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FFT:BUS:YINCrement                                   #0160  SET 003A6420  GET 003A6464  P1_Float64
FFT:BUS:YORigin                                      #0159  SET 003A639C  GET 003A63E0  P1_Float64
FFT:BUS:YUNits                                       #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FFT:DISPlay                                          #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FFT:FFT:CENTer                                       #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FFT:FFT:PHASe:REFerence                              #0152  SET 003A6054  GET 003A6078  P0_008A2560
FFT:FFT:SPAN                                         #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FFT:FFT:VTYPe                                        #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FFT:FFT:WINDow                                       #0151  SET 003A600C  GET 003A6030  P0_008A2278
FFT:FREQuency:HIGHpass                               #0154  SET 003A6144  GET 003A6188  P1_Float64
FFT:FREQuency:LOWPass                                #0153  SET 003A60C0  GET 003A6104  P1_Float64
FFT:GOFT:OPERation                                   #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FFT:GOFT:SOUR1                                       #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FFT:GOFT:SOUR2                                       #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FFT:GOFT:SOURCE1                                     #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FFT:GOFT:SOURCE2                                     #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FFT:INTegrate:IOFFset                                #0156  SET 003A6228  GET 003A624C  P1_Float64
FFT:LINear:GAIN                                      #0157  SET 003A6294  GET 003A62D8  P1_Float64
FFT:LINear:OFFSet                                    #0158  SET 003A6318  GET 003A635C  P1_Float64
FFT:MLOG:CLEar                                       #0164  SET 003A6630
FFT:MLOG:LENGth                                      #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FFT:MLOG:TMINimum                                    #0166  SET 003A66F0  GET 003A6734  P1_Float64
FFT:OFFSet                                           #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FFT:OPERation                                        #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FFT:RANGe                                            #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FFT:REFerence                                        #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FFT:SCALe                                            #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FFT:SETup                                            #0136                GET 003A5C58
FFT:SOUR                                             #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FFT:SOUR1                                            #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FFT:SOUR2                                            #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FFT:SOURCE                                           #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FFT:SOURCE1                                          #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FFT:SOURCE2                                          #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FFT:TRENd:MEASurement                                #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FFT:VIEW                                             #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FRANalysis                                           #0040                GET 003A47BC               <2>
FRANalysis:APPLy                                     #0041  SET 003A47D0
FRANalysis:DATA                                      #0042                GET 003A47D8
FRANalysis:ENABle                                    #0043  SET 003A4808  GET 003A482C  P1_BoolNrf
FRANalysis:FREQuency:MAXimum                         #0045  SET 003A4898  GET 003A48BC  P1_Float64
FRANalysis:FREQuency:MINimum                         #0044  SET 003A4850  GET 003A4874  P1_Float64
FRANalysis:FREQuency:MODE                            #0047  SET 003A4928  GET 003A494C  P0_008A1E74
FRANalysis:FREQuency:SINGle                          #0046  SET 003A48E0  GET 003A4904  P1_Float64
FRANalysis:FREQuency:STARt                           #0044  SET 003A4850  GET 003A4874  P1_Float64
FRANalysis:FREQuency:STOP                            #0045  SET 003A4898  GET 003A48BC  P1_Float64
FRANalysis:PPDecade                                  #0051  SET 003A4A60  GET 003A4A84  P0_008A1D90
FRANalysis:RUN                                       #0041  SET 003A47D0
FRANalysis:SOURce:INPut                              #0048  SET 003A4970  GET 003A4994  P0_008A4DAC
FRANalysis:SOURce:OUTPut                             #0049  SET 003A49B8  GET 003A49DC  P0_008A4DAC
FRANalysis:SWEep:POINts                              #0052  SET 003A4AA8  GET 003A4ACC  P0_008A1D90
FRANalysis:TRACe                                     #0050  SET 003A49F0  GET 003A4A40  P0_008A1ED0
FRANalysis:WGEN:LOAD                                 #0054  SET 003A4B60  GET 003A4B84  P0_008A4B9C
FRANalysis:WGEN:VOLTage                              #0053  SET 003A4AE0  GET 003A4B28  P1_Float64
FUNC                                                 #0136                GET 003A5C58               <0>
FUNC1                                                #0136                GET 003A5C58               <0>
FUNC1:AUToscale                                      #0144  SET 003A5E3C
FUNC1:BUS:CLOCk                                      #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FUNC1:BUS:SLOPe                                      #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FUNC1:BUS:YINCrement                                 #0160  SET 003A6420  GET 003A6464  P1_Float64
FUNC1:BUS:YORigin                                    #0159  SET 003A639C  GET 003A63E0  P1_Float64
FUNC1:BUS:YUNits                                     #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FUNC1:DISPlay                                        #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNC1:FFT:CENTer                                     #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FUNC1:FFT:PHASe:REFerence                            #0152  SET 003A6054  GET 003A6078  P0_008A2560
FUNC1:FFT:SPAN                                       #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FUNC1:FFT:VTYPe                                      #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FUNC1:FFT:WINDow                                     #0151  SET 003A600C  GET 003A6030  P0_008A2278
FUNC1:FREQuency:HIGHpass                             #0154  SET 003A6144  GET 003A6188  P1_Float64
FUNC1:FREQuency:LOWPass                              #0153  SET 003A60C0  GET 003A6104  P1_Float64
FUNC1:GOFT:OPERation                                 #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FUNC1:GOFT:SOUR1                                     #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNC1:GOFT:SOUR2                                     #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNC1:GOFT:SOURCE1                                   #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNC1:GOFT:SOURCE2                                   #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNC1:INTegrate:IOFFset                              #0156  SET 003A6228  GET 003A624C  P1_Float64
FUNC1:LINear:GAIN                                    #0157  SET 003A6294  GET 003A62D8  P1_Float64
FUNC1:LINear:OFFSet                                  #0158  SET 003A6318  GET 003A635C  P1_Float64
FUNC1:MLOG:CLEar                                     #0164  SET 003A6630
FUNC1:MLOG:LENGth                                    #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FUNC1:MLOG:TMINimum                                  #0166  SET 003A66F0  GET 003A6734  P1_Float64
FUNC1:OFFSet                                         #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNC1:OPERation                                      #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FUNC1:RANGe                                          #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FUNC1:REFerence                                      #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNC1:SCALe                                          #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FUNC1:SETup                                          #0136                GET 003A5C58
FUNC1:SOUR                                           #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC1:SOUR1                                          #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC1:SOUR2                                          #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNC1:SOURCE                                         #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC1:SOURCE1                                        #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC1:SOURCE2                                        #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNC1:TRENd:MEASurement                              #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FUNC1:VIEW                                           #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNC2                                                #0136                GET 003A5C58               <1>
FUNC2:AUToscale                                      #0144  SET 003A5E3C
FUNC2:BUS:CLOCk                                      #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FUNC2:BUS:SLOPe                                      #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FUNC2:BUS:YINCrement                                 #0160  SET 003A6420  GET 003A6464  P1_Float64
FUNC2:BUS:YORigin                                    #0159  SET 003A639C  GET 003A63E0  P1_Float64
FUNC2:BUS:YUNits                                     #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FUNC2:DISPlay                                        #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNC2:FFT:CENTer                                     #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FUNC2:FFT:PHASe:REFerence                            #0152  SET 003A6054  GET 003A6078  P0_008A2560
FUNC2:FFT:SPAN                                       #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FUNC2:FFT:VTYPe                                      #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FUNC2:FFT:WINDow                                     #0151  SET 003A600C  GET 003A6030  P0_008A2278
FUNC2:FREQuency:HIGHpass                             #0154  SET 003A6144  GET 003A6188  P1_Float64
FUNC2:FREQuency:LOWPass                              #0153  SET 003A60C0  GET 003A6104  P1_Float64
FUNC2:GOFT:OPERation                                 #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FUNC2:GOFT:SOUR1                                     #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNC2:GOFT:SOUR2                                     #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNC2:GOFT:SOURCE1                                   #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNC2:GOFT:SOURCE2                                   #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNC2:INTegrate:IOFFset                              #0156  SET 003A6228  GET 003A624C  P1_Float64
FUNC2:LINear:GAIN                                    #0157  SET 003A6294  GET 003A62D8  P1_Float64
FUNC2:LINear:OFFSet                                  #0158  SET 003A6318  GET 003A635C  P1_Float64
FUNC2:MLOG:CLEar                                     #0164  SET 003A6630
FUNC2:MLOG:LENGth                                    #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FUNC2:MLOG:TMINimum                                  #0166  SET 003A66F0  GET 003A6734  P1_Float64
FUNC2:OFFSet                                         #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNC2:OPERation                                      #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FUNC2:RANGe                                          #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FUNC2:REFerence                                      #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNC2:SCALe                                          #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FUNC2:SETup                                          #0136                GET 003A5C58
FUNC2:SOUR                                           #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC2:SOUR1                                          #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC2:SOUR2                                          #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNC2:SOURCE                                         #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC2:SOURCE1                                        #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC2:SOURCE2                                        #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNC2:TRENd:MEASurement                              #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FUNC2:VIEW                                           #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNC:AUToscale                                       #0144  SET 003A5E3C
FUNC:BUS:CLOCk                                       #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FUNC:BUS:SLOPe                                       #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FUNC:BUS:YINCrement                                  #0160  SET 003A6420  GET 003A6464  P1_Float64
FUNC:BUS:YORigin                                     #0159  SET 003A639C  GET 003A63E0  P1_Float64
FUNC:BUS:YUNits                                      #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FUNC:DISPlay                                         #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNC:FFT:CENTer                                      #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FUNC:FFT:PHASe:REFerence                             #0152  SET 003A6054  GET 003A6078  P0_008A2560
FUNC:FFT:SPAN                                        #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FUNC:FFT:VTYPe                                       #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FUNC:FFT:WINDow                                      #0151  SET 003A600C  GET 003A6030  P0_008A2278
FUNC:FREQuency:HIGHpass                              #0154  SET 003A6144  GET 003A6188  P1_Float64
FUNC:FREQuency:LOWPass                               #0153  SET 003A60C0  GET 003A6104  P1_Float64
FUNC:GOFT:OPERation                                  #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FUNC:GOFT:SOUR1                                      #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNC:GOFT:SOUR2                                      #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNC:GOFT:SOURCE1                                    #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNC:GOFT:SOURCE2                                    #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNC:INTegrate:IOFFset                               #0156  SET 003A6228  GET 003A624C  P1_Float64
FUNC:LINear:GAIN                                     #0157  SET 003A6294  GET 003A62D8  P1_Float64
FUNC:LINear:OFFSet                                   #0158  SET 003A6318  GET 003A635C  P1_Float64
FUNC:MLOG:CLEar                                      #0164  SET 003A6630
FUNC:MLOG:LENGth                                     #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FUNC:MLOG:TMINimum                                   #0166  SET 003A66F0  GET 003A6734  P1_Float64
FUNC:OFFSet                                          #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNC:OPERation                                       #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FUNC:RANGe                                           #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FUNC:REFerence                                       #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNC:SCALe                                           #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FUNC:SETup                                           #0136                GET 003A5C58
FUNC:SOUR                                            #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC:SOUR1                                           #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC:SOUR2                                           #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNC:SOURCE                                          #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC:SOURCE1                                         #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNC:SOURCE2                                         #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNC:TRENd:MEASurement                               #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FUNC:VIEW                                            #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNCTION                                             #0136                GET 003A5C58               <0>
FUNCTION1                                            #0136                GET 003A5C58               <0>
FUNCTION1:AUToscale                                  #0144  SET 003A5E3C
FUNCTION1:BUS:CLOCk                                  #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FUNCTION1:BUS:SLOPe                                  #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FUNCTION1:BUS:YINCrement                             #0160  SET 003A6420  GET 003A6464  P1_Float64
FUNCTION1:BUS:YORigin                                #0159  SET 003A639C  GET 003A63E0  P1_Float64
FUNCTION1:BUS:YUNits                                 #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FUNCTION1:DISPlay                                    #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNCTION1:FFT:CENTer                                 #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FUNCTION1:FFT:PHASe:REFerence                        #0152  SET 003A6054  GET 003A6078  P0_008A2560
FUNCTION1:FFT:SPAN                                   #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FUNCTION1:FFT:VTYPe                                  #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FUNCTION1:FFT:WINDow                                 #0151  SET 003A600C  GET 003A6030  P0_008A2278
FUNCTION1:FREQuency:HIGHpass                         #0154  SET 003A6144  GET 003A6188  P1_Float64
FUNCTION1:FREQuency:LOWPass                          #0153  SET 003A60C0  GET 003A6104  P1_Float64
FUNCTION1:GOFT:OPERation                             #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FUNCTION1:GOFT:SOUR1                                 #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNCTION1:GOFT:SOUR2                                 #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNCTION1:GOFT:SOURCE1                               #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNCTION1:GOFT:SOURCE2                               #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNCTION1:INTegrate:IOFFset                          #0156  SET 003A6228  GET 003A624C  P1_Float64
FUNCTION1:LINear:GAIN                                #0157  SET 003A6294  GET 003A62D8  P1_Float64
FUNCTION1:LINear:OFFSet                              #0158  SET 003A6318  GET 003A635C  P1_Float64
FUNCTION1:MLOG:CLEar                                 #0164  SET 003A6630
FUNCTION1:MLOG:LENGth                                #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FUNCTION1:MLOG:TMINimum                              #0166  SET 003A66F0  GET 003A6734  P1_Float64
FUNCTION1:OFFSet                                     #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNCTION1:OPERation                                  #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FUNCTION1:RANGe                                      #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FUNCTION1:REFerence                                  #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNCTION1:SCALe                                      #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FUNCTION1:SETup                                      #0136                GET 003A5C58
FUNCTION1:SOUR                                       #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION1:SOUR1                                      #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION1:SOUR2                                      #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNCTION1:SOURCE                                     #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION1:SOURCE1                                    #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION1:SOURCE2                                    #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNCTION1:TRENd:MEASurement                          #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FUNCTION1:VIEW                                       #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNCTION2                                            #0136                GET 003A5C58               <1>
FUNCTION2:AUToscale                                  #0144  SET 003A5E3C
FUNCTION2:BUS:CLOCk                                  #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FUNCTION2:BUS:SLOPe                                  #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FUNCTION2:BUS:YINCrement                             #0160  SET 003A6420  GET 003A6464  P1_Float64
FUNCTION2:BUS:YORigin                                #0159  SET 003A639C  GET 003A63E0  P1_Float64
FUNCTION2:BUS:YUNits                                 #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FUNCTION2:DISPlay                                    #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNCTION2:FFT:CENTer                                 #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FUNCTION2:FFT:PHASe:REFerence                        #0152  SET 003A6054  GET 003A6078  P0_008A2560
FUNCTION2:FFT:SPAN                                   #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FUNCTION2:FFT:VTYPe                                  #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FUNCTION2:FFT:WINDow                                 #0151  SET 003A600C  GET 003A6030  P0_008A2278
FUNCTION2:FREQuency:HIGHpass                         #0154  SET 003A6144  GET 003A6188  P1_Float64
FUNCTION2:FREQuency:LOWPass                          #0153  SET 003A60C0  GET 003A6104  P1_Float64
FUNCTION2:GOFT:OPERation                             #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FUNCTION2:GOFT:SOUR1                                 #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNCTION2:GOFT:SOUR2                                 #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNCTION2:GOFT:SOURCE1                               #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNCTION2:GOFT:SOURCE2                               #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNCTION2:INTegrate:IOFFset                          #0156  SET 003A6228  GET 003A624C  P1_Float64
FUNCTION2:LINear:GAIN                                #0157  SET 003A6294  GET 003A62D8  P1_Float64
FUNCTION2:LINear:OFFSet                              #0158  SET 003A6318  GET 003A635C  P1_Float64
FUNCTION2:MLOG:CLEar                                 #0164  SET 003A6630
FUNCTION2:MLOG:LENGth                                #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FUNCTION2:MLOG:TMINimum                              #0166  SET 003A66F0  GET 003A6734  P1_Float64
FUNCTION2:OFFSet                                     #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNCTION2:OPERation                                  #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FUNCTION2:RANGe                                      #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FUNCTION2:REFerence                                  #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNCTION2:SCALe                                      #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FUNCTION2:SETup                                      #0136                GET 003A5C58
FUNCTION2:SOUR                                       #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION2:SOUR1                                      #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION2:SOUR2                                      #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNCTION2:SOURCE                                     #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION2:SOURCE1                                    #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION2:SOURCE2                                    #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNCTION2:TRENd:MEASurement                          #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FUNCTION2:VIEW                                       #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNCTION:AUToscale                                   #0144  SET 003A5E3C
FUNCTION:BUS:CLOCk                                   #0162  SET 003A6528  GET 003A656C  P0_008A23FC
FUNCTION:BUS:SLOPe                                   #0163  SET 003A65AC  GET 003A65F0  P0_008A2530
FUNCTION:BUS:YINCrement                              #0160  SET 003A6420  GET 003A6464  P1_Float64
FUNCTION:BUS:YORigin                                 #0159  SET 003A639C  GET 003A63E0  P1_Float64
FUNCTION:BUS:YUNits                                  #0161  SET 003A64A4  GET 003A64E8  P0_008A23A8
FUNCTION:DISPlay                                     #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
FUNCTION:FFT:CENTer                                  #0148  SET 003A5F34  GET 003A5F58  P1_Float64
FUNCTION:FFT:PHASe:REFerence                         #0152  SET 003A6054  GET 003A6078  P0_008A2560
FUNCTION:FFT:SPAN                                    #0149  SET 003A5F7C  GET 003A5FA0  P1_Float64
FUNCTION:FFT:VTYPe                                   #0150  SET 003A5FC4  GET 003A5FE8  P0_008A22A4
FUNCTION:FFT:WINDow                                  #0151  SET 003A600C  GET 003A6030  P0_008A2278
FUNCTION:FREQuency:HIGHpass                          #0154  SET 003A6144  GET 003A6188  P1_Float64
FUNCTION:FREQuency:LOWPass                           #0153  SET 003A60C0  GET 003A6104  P1_Float64
FUNCTION:GOFT:OPERation                              #0145  SET 003A5E5C  GET 003A5E80  P0_008A2254
FUNCTION:GOFT:SOUR1                                  #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNCTION:GOFT:SOUR2                                  #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNCTION:GOFT:SOURCE1                                #0146  SET 003A5EA4  GET 003A5EC8  P0_008A41A0
FUNCTION:GOFT:SOURCE2                                #0147  SET 003A5EEC  GET 003A5F10  P0_008A41A0
FUNCTION:INTegrate:IOFFset                           #0156  SET 003A6228  GET 003A624C  P1_Float64
FUNCTION:LINear:GAIN                                 #0157  SET 003A6294  GET 003A62D8  P1_Float64
FUNCTION:LINear:OFFSet                               #0158  SET 003A6318  GET 003A635C  P1_Float64
FUNCTION:MLOG:CLEar                                  #0164  SET 003A6630
FUNCTION:MLOG:LENGth                                 #0165  SET 003A666C  GET 003A66B0  P0_008A1D90
FUNCTION:MLOG:TMINimum                               #0166  SET 003A66F0  GET 003A6734  P1_Float64
FUNCTION:OFFSet                                      #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNCTION:OPERation                                   #0139  SET 003A5D0C  GET 003A5D30  P0_008A21B0
FUNCTION:RANGe                                       #0140  SET 003A5D44  GET 003A5D68  P0_008A1D90
FUNCTION:REFerence                                   #0138  SET 003A5CC4  GET 003A5CE8  P1_Float64
FUNCTION:SCALe                                       #0141  SET 003A5D8C  GET 003A5DB0  P1_Float64
FUNCTION:SETup                                       #0136                GET 003A5C58
FUNCTION:SOUR                                        #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION:SOUR1                                       #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION:SOUR2                                       #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNCTION:SOURCE                                      #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION:SOURCE1                                     #0142  SET 003A5DC4  GET 003A5DD4  P0_008A22C8
FUNCTION:SOURCE2                                     #0143  SET 003A5DF4  GET 003A5E18  P0_008A4DAC
FUNCTION:TRENd:MEASurement                           #0155  SET 003A61C8  GET 003A620C  P0_008A2360
FUNCTION:VIEW                                        #0137  SET 003A5C7C  GET 003A5CA0  P1_BoolNrf
HARD:ACTIVeprinter                                   #0168  SET 003A676C  GET 003A678C  P1_Int32
HARD:APRinter                                        #0168  SET 003A676C  GET 003A678C  P1_Int32
HARD:AREA                                            #0169  SET 003A67A8  GET 003A67CC  P0_008A33D8
HARD:DESTination                                     #0181  SET 003A69D0  GET 003A69DC  P0_008A2578
HARD:FACTors                                         #0170  SET 003A67F0  GET 003A6814  P1_BoolNrf
HARD:FFEed                                           #0171  SET 003A6838  GET 003A685C  P1_BoolNrf
HARD:FILename                                        #0313  SET 003A8F24  GET 003A8F30  P1_String
HARD:GRAYscale                                       #0182  SET 003A69E8  GET 003A69F4  P1_BoolNrf
HARD:IGColors                                        #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HARD:INKSaver                                        #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HARD:LAYout                                          #0173  SET 003A68C8  GET 003A68EC  P0_008A25BC
HARD:NETWork:ADDRess                                 #0177  SET 003A6980  GET 003A698C  P1_String
HARD:NETWork:APPLy                                   #0178  SET 003A6998
HARD:NETWork:DOMain                                  #0183  SET 003A6A00  GET 003A6A0C  P1_String
HARD:NETWork:PASSword                                #0185  SET 003A6A30                P1_String
HARD:NETWork:SLOT                                    #0176  SET 003A6968  GET 003A6974  P0_008A25E0
HARD:NETWork:USERname                                #0184  SET 003A6A18  GET 003A6A24  P1_String
HARD:PALette                                         #0174  SET 003A6910  GET 003A6934  P0_008A345C
HARD:PRIN:LIST                                       #0186                GET 003A6A3C
HARD:PRINT:LIST                                      #0186                GET 003A6A3C
HARD:PRINTER:LIST                                    #0186                GET 003A6A3C
HARD:SDUMp:DATa                                      #0180                GET 003A69B4
HARD:SDUMp:FORMat                                    #0179  SET 003A699C  GET 003A69A8  P0_008A259C
HARD:SETup                                           #0167                GET 003A6754
HARD:STARt                                           #0175  SET 003A6958
HARDC:ACTIVeprinter                                  #0168  SET 003A676C  GET 003A678C  P1_Int32
HARDC:APRinter                                       #0168  SET 003A676C  GET 003A678C  P1_Int32
HARDC:AREA                                           #0169  SET 003A67A8  GET 003A67CC  P0_008A33D8
HARDC:DESTination                                    #0181  SET 003A69D0  GET 003A69DC  P0_008A2578
HARDC:FACTors                                        #0170  SET 003A67F0  GET 003A6814  P1_BoolNrf
HARDC:FFEed                                          #0171  SET 003A6838  GET 003A685C  P1_BoolNrf
HARDC:FILename                                       #0313  SET 003A8F24  GET 003A8F30  P1_String
HARDC:GRAYscale                                      #0182  SET 003A69E8  GET 003A69F4  P1_BoolNrf
HARDC:IGColors                                       #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HARDC:INKSaver                                       #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HARDC:LAYout                                         #0173  SET 003A68C8  GET 003A68EC  P0_008A25BC
HARDC:NETWork:ADDRess                                #0177  SET 003A6980  GET 003A698C  P1_String
HARDC:NETWork:APPLy                                  #0178  SET 003A6998
HARDC:NETWork:DOMain                                 #0183  SET 003A6A00  GET 003A6A0C  P1_String
HARDC:NETWork:PASSword                               #0185  SET 003A6A30                P1_String
HARDC:NETWork:SLOT                                   #0176  SET 003A6968  GET 003A6974  P0_008A25E0
HARDC:NETWork:USERname                               #0184  SET 003A6A18  GET 003A6A24  P1_String
HARDC:PALette                                        #0174  SET 003A6910  GET 003A6934  P0_008A345C
HARDC:PRIN:LIST                                      #0186                GET 003A6A3C
HARDC:PRINT:LIST                                     #0186                GET 003A6A3C
HARDC:PRINTER:LIST                                   #0186                GET 003A6A3C
HARDC:SDUMp:DATa                                     #0180                GET 003A69B4
HARDC:SDUMp:FORMat                                   #0179  SET 003A699C  GET 003A69A8  P0_008A259C
HARDC:SETup                                          #0167                GET 003A6754
HARDC:STARt                                          #0175  SET 003A6958
HARDCOPY:ACTIVeprinter                               #0168  SET 003A676C  GET 003A678C  P1_Int32
HARDCOPY:APRinter                                    #0168  SET 003A676C  GET 003A678C  P1_Int32
HARDCOPY:AREA                                        #0169  SET 003A67A8  GET 003A67CC  P0_008A33D8
HARDCOPY:DESTination                                 #0181  SET 003A69D0  GET 003A69DC  P0_008A2578
HARDCOPY:FACTors                                     #0170  SET 003A67F0  GET 003A6814  P1_BoolNrf
HARDCOPY:FFEed                                       #0171  SET 003A6838  GET 003A685C  P1_BoolNrf
HARDCOPY:FILename                                    #0313  SET 003A8F24  GET 003A8F30  P1_String
HARDCOPY:GRAYscale                                   #0182  SET 003A69E8  GET 003A69F4  P1_BoolNrf
HARDCOPY:IGColors                                    #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HARDCOPY:INKSaver                                    #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HARDCOPY:LAYout                                      #0173  SET 003A68C8  GET 003A68EC  P0_008A25BC
HARDCOPY:NETWork:ADDRess                             #0177  SET 003A6980  GET 003A698C  P1_String
HARDCOPY:NETWork:APPLy                               #0178  SET 003A6998
HARDCOPY:NETWork:DOMain                              #0183  SET 003A6A00  GET 003A6A0C  P1_String
HARDCOPY:NETWork:PASSword                            #0185  SET 003A6A30                P1_String
HARDCOPY:NETWork:SLOT                                #0176  SET 003A6968  GET 003A6974  P0_008A25E0
HARDCOPY:NETWork:USERname                            #0184  SET 003A6A18  GET 003A6A24  P1_String
HARDCOPY:PALette                                     #0174  SET 003A6910  GET 003A6934  P0_008A345C
HARDCOPY:PRIN:LIST                                   #0186                GET 003A6A3C
HARDCOPY:PRINT:LIST                                  #0186                GET 003A6A3C
HARDCOPY:PRINTER:LIST                                #0186                GET 003A6A3C
HARDCOPY:SDUMp:DATa                                  #0180                GET 003A69B4
HARDCOPY:SDUMp:FORMat                                #0179  SET 003A699C  GET 003A69A8  P0_008A259C
HARDCOPY:SETup                                       #0167                GET 003A6754
HARDCOPY:STARt                                       #0175  SET 003A6958
HCOPY:ACTIVeprinter                                  #0168  SET 003A676C  GET 003A678C  P1_Int32
HCOPY:APRinter                                       #0168  SET 003A676C  GET 003A678C  P1_Int32
HCOPY:AREA                                           #0169  SET 003A67A8  GET 003A67CC  P0_008A33D8
HCOPY:DESTination                                    #0181  SET 003A69D0  GET 003A69DC  P0_008A2578
HCOPY:FACTors                                        #0170  SET 003A67F0  GET 003A6814  P1_BoolNrf
HCOPY:FFEed                                          #0171  SET 003A6838  GET 003A685C  P1_BoolNrf
HCOPY:FILename                                       #0313  SET 003A8F24  GET 003A8F30  P1_String
HCOPY:GRAYscale                                      #0182  SET 003A69E8  GET 003A69F4  P1_BoolNrf
HCOPY:IGColors                                       #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HCOPY:INKSaver                                       #0172  SET 003A6880  GET 003A68A4  P1_BoolNrf
HCOPY:LAYout                                         #0173  SET 003A68C8  GET 003A68EC  P0_008A25BC
HCOPY:NETWork:ADDRess                                #0177  SET 003A6980  GET 003A698C  P1_String
HCOPY:NETWork:APPLy                                  #0178  SET 003A6998
HCOPY:NETWork:DOMain                                 #0183  SET 003A6A00  GET 003A6A0C  P1_String
HCOPY:NETWork:PASSword                               #0185  SET 003A6A30                P1_String
HCOPY:NETWork:SLOT                                   #0176  SET 003A6968  GET 003A6974  P0_008A25E0
HCOPY:NETWork:USERname                               #0184  SET 003A6A18  GET 003A6A24  P1_String
HCOPY:PALette                                        #0174  SET 003A6910  GET 003A6934  P0_008A345C
HCOPY:PRIN:LIST                                      #0186                GET 003A6A3C
HCOPY:PRINT:LIST                                     #0186                GET 003A6A3C
HCOPY:PRINTER:LIST                                   #0186                GET 003A6A3C
HCOPY:SDUMp:DATa                                     #0180                GET 003A69B4
HCOPY:SDUMp:FORMat                                   #0179  SET 003A699C  GET 003A69A8  P0_008A259C
HCOPY:SETup                                          #0167                GET 003A6754
HCOPY:STARt                                          #0175  SET 003A6958
HDR                                                  #0762  SET 003AF65C  GET 003AF66C  P1_BoolNrf
HEADer                                               #0762  SET 003AF65C  GET 003AF66C  P1_BoolNrf
HORizontal:DELay                                     #0730                GET 003AF38C
HORizontal:DELay:STATE                               #0731  SET 003AF398  GET 003AF3A4  P1_BoolNrf
HORizontal:DELay:TIMe                                #0732  SET 003AF3B0  GET 003AF3BC  P0_008A1D90
HORizontal:MAIn:SCAle                                #0733  SET 003AF3C8  GET 003AF3D4  P0_008A1D90
HORizontal:MAIn:SECdiv                               #0733  SET 003AF3C8  GET 003AF3D4  P0_008A1D90
HORizontal:POSition                                  #0617  SET 003AD798  GET 003AD7BC  P1_Float64
HORizontal:RECORDLength                              #0734  SET 003AF3E0  GET 003AF3EC  P0_008A1D90
HORizontal:RESOlution                                #0735  SET 003AF3F8  GET 003AF404  P0_008A5114
HORizontal:SCAle                                     #0733  SET 003AF3C8  GET 003AF3D4  P0_008A1D90
HORizontal:SECdiv                                    #0733  SET 003AF3C8  GET 003AF3D4  P0_008A1D90
HORizontal:TRIGger:POSition                          #0736  SET 003AF410  GET 003AF41C  P0_008A1D90
HWERegister:CONDition                                #0285                GET 003A8934
HWERegister:EVENt                                    #0284                GET 003A8910
HWEenable                                            #0283  SET 003A88C8  GET 003A88EC  P1_Int16
ID                                                   #0718                GET 003A41D4
IDN                                                  #0003                GET 003A41D4
LANGuage                                             #0719  SET 003AF28C  GET 003AF298  P0_008A501C
LCHAN0_7:DISPlay                                     #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
LCHAN0_7:SETup                                       #0090                GET 003A5218
LCHAN0_7:SIZE                                        #0094  SET 003A529C  GET 003A52C0  P0_008A2090
LCHAN0_7:THReshold                                   #0095  SET 003A52D4  GET 003A5314  P0_008A2070
LCHAN8_15:DISPlay                                    #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
LCHAN8_15:SETup                                      #0090                GET 003A5218
LCHAN8_15:SIZE                                       #0094  SET 003A529C  GET 003A52C0  P0_008A2090
LCHAN8_15:THReshold                                  #0095  SET 003A52D4  GET 003A5314  P0_008A2070
LISTer:DATA                                          #0114                GET 003A5634
LISTer:DISPlay                                       #0113  SET 003A5608  GET 003A5628  P0_008A2148
LISTer:REFerence                                     #0115  SET 003A566C  GET 003A56B0  P0_008A2174
LRN                                                  #0004                GET 003A41F0
LXI:IDENtify:STATe                                   #0607  SET 003AD648  GET 003AD66C  P1_BoolNrf
MARKer:MODE                                          #0188  SET 003A6A74  GET 003A6A80  P0_008A25F8
MARKer:SETup                                         #0187                GET 003A6A5C
MARKer:X1Position                                    #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <0>
MARKer:X1Y1source                                    #0189  SET 003A6A8C  GET 003A6AB0  P0_008A261C  <0>
MARKer:X2Position                                    #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <1>
MARKer:X2Y2source                                    #0190  SET 003A6A8C  GET 003A6AD8  P0_008A261C  <1>
MARKer:XDELta                                        #0191  SET 003A6AEC  GET 003A6AFC               <4>
MARKer:XUNits                                        #0192  SET 003A6B1C  GET 003A6B40  P0_008A27B4
MARKer:XUNits:USE                                    #0194  SET 003A6BAC
MARKer:Y1Position                                    #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <2>
MARKer:Y2Position                                    #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <3>
MARKer:YDELta                                        #0191  SET 003A6AEC  GET 003A6AFC               <5>
MARKer:YUNits                                        #0193  SET 003A6B64  GET 003A6B88  P0_008A27D8
MARKer:YUNits:USE                                    #0195  SET 003A6BCC
MATH:HORizontal:POSition                             #0826  SET 003AFC78  GET 003AFC84  P0_008A1D90
MATH:HORizontal:SCALe                                #0825  SET 003AFC60  GET 003AFC6C  P0_008A1D90
MATH:HORizontal:UNITs                                #0827  SET 003AFC90  GET 003AFC9C  P1_String
MATH:SPECTral:MAG                                    #0832  SET 003AFD08  GET 003AFD14  P0_008A5600
MATH:SPECTral:WINdow                                 #0831  SET 003AFCF0  GET 003AFCFC  P0_008A55A8
MATH:TYPe                                            #0824  SET 003AFC48  GET 003AFC54  P0_008A55D4
MATH:VAR1                                            #0822  SET 003AFC18  GET 003AFC24  P0_008A1D90
MATH:VAR2                                            #0823  SET 003AFC30  GET 003AFC3C  P0_008A1D90
MATH:VERTical:POSition                               #0829  SET 003AFCC0  GET 003AFCCC  P0_008A1D90
MATH:VERTical:SCALe                                  #0828  SET 003AFCA8  GET 003AFCB4  P0_008A1D90
MATH:VERTical:UNITs                                  #0830  SET 003AFCD8  GET 003AFCE4  P1_String
MEASUrement:IMMed:COUNt                              #0750                GET 003AF588
MEASUrement:IMMed:DATa                               #0739                GET 003AF458
MEASUrement:IMMed:DELay                              #0740                GET 003AF468
MEASUrement:IMMed:DELay:DIREction                    #0741  SET 003AF478  GET 003AF488  P0_008A512C
MEASUrement:IMMed:DELay:EDGE1                        #0742  SET 003AF498  GET 003AF4A8  P0_008A5140
MEASUrement:IMMed:DELay:EDGE2                        #0743  SET 003AF4B8  GET 003AF4C8  P0_008A5140
MEASUrement:IMMed:MAXimum                            #0751                GET 003AF598
MEASUrement:IMMed:MEAN                               #0752                GET 003AF5A8
MEASUrement:IMMed:MINImum                            #0753                GET 003AF5B8
MEASUrement:IMMed:SOURCE1                            #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:IMMed:SOURCE2                            #0745  SET 003AF4F8  GET 003AF508  P0_008A4FC8
MEASUrement:IMMed:SOUrce                             #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:IMMed:STATE                              #0746  SET 003AF518  GET 003AF528  P1_BoolNrf
MEASUrement:IMMed:STDdev                             #0754                GET 003AF5C8
MEASUrement:IMMed:TYPe                               #0747  SET 003AF538  GET 003AF548  P0_008A5158
MEASUrement:IMMed:UNIts                              #0748  SET 003AF558  GET 003AF568  P1_String
MEASUrement:IMMed:VALue                              #0749                GET 003AF578
MEASUrement:INDICators:STATE                         #0755  SET 003AF5D8  GET 003AF5E4  P0_008A521C
MEASUrement:MEAS1:COUNt                              #0750                GET 003AF588
MEASUrement:MEAS1:DATa                               #0739                GET 003AF458
MEASUrement:MEAS1:DELay                              #0740                GET 003AF468
MEASUrement:MEAS1:DELay:DIREction                    #0741  SET 003AF478  GET 003AF488  P0_008A512C
MEASUrement:MEAS1:DELay:EDGE1                        #0742  SET 003AF498  GET 003AF4A8  P0_008A5140
MEASUrement:MEAS1:DELay:EDGE2                        #0743  SET 003AF4B8  GET 003AF4C8  P0_008A5140
MEASUrement:MEAS1:MAXimum                            #0751                GET 003AF598
MEASUrement:MEAS1:MEAN                               #0752                GET 003AF5A8
MEASUrement:MEAS1:MINImum                            #0753                GET 003AF5B8
MEASUrement:MEAS1:SOURCE1                            #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS1:SOURCE2                            #0745  SET 003AF4F8  GET 003AF508  P0_008A4FC8
MEASUrement:MEAS1:SOUrce                             #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS1:STATE                              #0746  SET 003AF518  GET 003AF528  P1_BoolNrf
MEASUrement:MEAS1:STDdev                             #0754                GET 003AF5C8
MEASUrement:MEAS1:TYPe                               #0747  SET 003AF538  GET 003AF548  P0_008A5158
MEASUrement:MEAS1:UNIts                              #0748  SET 003AF558  GET 003AF568  P1_String
MEASUrement:MEAS1:VALue                              #0749                GET 003AF578
MEASUrement:MEAS2:COUNt                              #0750                GET 003AF588
MEASUrement:MEAS2:DATa                               #0739                GET 003AF458
MEASUrement:MEAS2:DELay                              #0740                GET 003AF468
MEASUrement:MEAS2:DELay:DIREction                    #0741  SET 003AF478  GET 003AF488  P0_008A512C
MEASUrement:MEAS2:DELay:EDGE1                        #0742  SET 003AF498  GET 003AF4A8  P0_008A5140
MEASUrement:MEAS2:DELay:EDGE2                        #0743  SET 003AF4B8  GET 003AF4C8  P0_008A5140
MEASUrement:MEAS2:MAXimum                            #0751                GET 003AF598
MEASUrement:MEAS2:MEAN                               #0752                GET 003AF5A8
MEASUrement:MEAS2:MINImum                            #0753                GET 003AF5B8
MEASUrement:MEAS2:SOURCE1                            #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS2:SOURCE2                            #0745  SET 003AF4F8  GET 003AF508  P0_008A4FC8
MEASUrement:MEAS2:SOUrce                             #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS2:STATE                              #0746  SET 003AF518  GET 003AF528  P1_BoolNrf
MEASUrement:MEAS2:STDdev                             #0754                GET 003AF5C8
MEASUrement:MEAS2:TYPe                               #0747  SET 003AF538  GET 003AF548  P0_008A5158
MEASUrement:MEAS2:UNIts                              #0748  SET 003AF558  GET 003AF568  P1_String
MEASUrement:MEAS2:VALue                              #0749                GET 003AF578
MEASUrement:MEAS3:COUNt                              #0750                GET 003AF588
MEASUrement:MEAS3:DATa                               #0739                GET 003AF458
MEASUrement:MEAS3:DELay                              #0740                GET 003AF468
MEASUrement:MEAS3:DELay:DIREction                    #0741  SET 003AF478  GET 003AF488  P0_008A512C
MEASUrement:MEAS3:DELay:EDGE1                        #0742  SET 003AF498  GET 003AF4A8  P0_008A5140
MEASUrement:MEAS3:DELay:EDGE2                        #0743  SET 003AF4B8  GET 003AF4C8  P0_008A5140
MEASUrement:MEAS3:MAXimum                            #0751                GET 003AF598
MEASUrement:MEAS3:MEAN                               #0752                GET 003AF5A8
MEASUrement:MEAS3:MINImum                            #0753                GET 003AF5B8
MEASUrement:MEAS3:SOURCE1                            #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS3:SOURCE2                            #0745  SET 003AF4F8  GET 003AF508  P0_008A4FC8
MEASUrement:MEAS3:SOUrce                             #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS3:STATE                              #0746  SET 003AF518  GET 003AF528  P1_BoolNrf
MEASUrement:MEAS3:STDdev                             #0754                GET 003AF5C8
MEASUrement:MEAS3:TYPe                               #0747  SET 003AF538  GET 003AF548  P0_008A5158
MEASUrement:MEAS3:UNIts                              #0748  SET 003AF558  GET 003AF568  P1_String
MEASUrement:MEAS3:VALue                              #0749                GET 003AF578
MEASUrement:MEAS4:COUNt                              #0750                GET 003AF588
MEASUrement:MEAS4:DATa                               #0739                GET 003AF458
MEASUrement:MEAS4:DELay                              #0740                GET 003AF468
MEASUrement:MEAS4:DELay:DIREction                    #0741  SET 003AF478  GET 003AF488  P0_008A512C
MEASUrement:MEAS4:DELay:EDGE1                        #0742  SET 003AF498  GET 003AF4A8  P0_008A5140
MEASUrement:MEAS4:DELay:EDGE2                        #0743  SET 003AF4B8  GET 003AF4C8  P0_008A5140
MEASUrement:MEAS4:MAXimum                            #0751                GET 003AF598
MEASUrement:MEAS4:MEAN                               #0752                GET 003AF5A8
MEASUrement:MEAS4:MINImum                            #0753                GET 003AF5B8
MEASUrement:MEAS4:SOURCE1                            #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS4:SOURCE2                            #0745  SET 003AF4F8  GET 003AF508  P0_008A4FC8
MEASUrement:MEAS4:SOUrce                             #0744  SET 003AF4D8  GET 003AF4E8  P0_008A4FC8
MEASUrement:MEAS4:STATE                              #0746  SET 003AF518  GET 003AF528  P1_BoolNrf
MEASUrement:MEAS4:STDdev                             #0754                GET 003AF5C8
MEASUrement:MEAS4:TYPe                               #0747  SET 003AF538  GET 003AF548  P0_008A5158
MEASUrement:MEAS4:UNIts                              #0748  SET 003AF558  GET 003AF568  P1_String
MEASUrement:MEAS4:VALue                              #0749                GET 003AF578
MEASUrement:REFLevel                                 #0756                GET 003AF5F0
MEASUrement:REFLevel:ABSolute:HIGH                   #0757  SET 003AF5FC  GET 003AF60C  P0_008A1D90  <0>
MEASUrement:REFLevel:ABSolute:LOW                    #0757  SET 003AF5FC  GET 003AF60C  P0_008A1D90  <1>
MEASUrement:REFLevel:ABSolute:MID                    #0757  SET 003AF5FC  GET 003AF60C  P0_008A1D90  <2>
MEASUrement:REFLevel:ABSolute:MID2                   #0757  SET 003AF5FC  GET 003AF60C  P0_008A1D90  <2>
MEASUrement:REFLevel:METHod                          #0758  SET 003AF61C  GET 003AF628  P0_008A5208
MEASUrement:REFLevel:PERCent:HIGH                    #0759  SET 003AF634  GET 003AF644  P0_008A1D90  <0>
MEASUrement:REFLevel:PERCent:LOW                     #0759  SET 003AF634  GET 003AF644  P0_008A1D90  <1>
MEASUrement:REFLevel:PERCent:MID                     #0759  SET 003AF634  GET 003AF644  P0_008A1D90  <2>
MEASUrement:REFLevel:PERCent:MID2                    #0759  SET 003AF634  GET 003AF644  P0_008A1D90  <2>
MEASUrement:SNAPShot                                 #0760  SET 003AF654
MEASure                                              #0241                GET 003A78A0
MEASure:ACRms                                        #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <24>
MEASure:ALL                                          #0273  SET 003A85F0
MEASure:ANGLe                                        #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <6>
MEASure:APParent                                     #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <4>
MEASure:AREa                                         #0247  SET 003A7AC8  GET 003A7B00  P0_008A283C
MEASure:BRATe                                        #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <33>
MEASure:BWIDth                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <23>
MEASure:CLEar                                        #0251  SET 003A7E8C
MEASure:COUNter                                      #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <17>
MEASure:CPLoss                                       #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <11>
MEASure:CRESt                                        #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <27>
MEASure:DEFine                                       #0250  SET 003A7D30  GET 003A7E24  P0_008A2BCC
MEASure:DELTatime                                    #0243  SET 003A78FC  GET 003A794C  P0_008A2BE4  <0>
MEASure:DELay                                        #0243  SET 003A78FC  GET 003A794C  P0_008A2BE4  <0>
MEASure:DUAL:CHARge                                  #0266  SET 003A8228  GET 003A8298  P0_008A283C
MEASure:DUAL:VAMPlitude                              #0265  SET 003A8178  GET 003A81C8  P0_008A2BE4  <13>
MEASure:DUAL:VAVerage                                #0267  SET 003A8314  GET 003A8384  P0_008A283C
MEASure:DUAL:VBASe                                   #0265  SET 003A8178  GET 003A81C8  P0_008A2BE4  <14>
MEASure:DUAL:VPP                                     #0265  SET 003A8178  GET 003A81C8  P0_008A2BE4  <12>
MEASure:DUAL:VRMS                                    #0268  SET 003A8400  GET 003A8480  P0_008A29EC
MEASure:DUTYcycle                                    #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <10>
MEASure:EFBits                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <25>
MEASure:EFFiciency                                   #0264  SET 003A8168  GET 003A816C
MEASure:ELOSs                                        #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <32>
MEASure:ENABle                                       #0272  SET 003A85A8  GET 003A85CC  P1_BoolNrf
MEASure:FACTor                                       #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <3>
MEASure:FALLtime                                     #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <12>
MEASure:FREQuency                                    #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <6>
MEASure:IPOWer                                       #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <7>
MEASure:LOWer                                        #0270  SET 003A8530  GET 003A8540  P1_Float64   <1>
MEASure:NDUT                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <34>
MEASure:NDUTYCYCLE                                   #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <34>
MEASure:NDUTy                                        #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <34>
MEASure:NEDGes                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <19>
MEASure:NPULses                                      #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <21>
MEASure:NWIDth                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <9>
MEASure:OFFTime                                      #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <10>
MEASure:ONTime                                       #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <9>
MEASure:OPOWer                                       #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <8>
MEASure:OVERshoot                                    #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <13>
MEASure:PCURrent                                     #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <29>
MEASure:PEDGes                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <20>
MEASure:PERiod                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <7>
MEASure:PHASe                                        #0243  SET 003A78FC  GET 003A794C  P0_008A2BE4  <1>
MEASure:PLOSs                                        #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <31>
MEASure:PPULses                                      #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <22>
MEASure:PREShoot                                     #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <14>
MEASure:PWIDth                                       #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <8>
MEASure:REACtive                                     #0263  SET 003A80B8  GET 003A8108  P0_008A4C04  <5>
MEASure:REAL                                         #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <26>
MEASure:RESults                                      #0255                GET 003A7F5C
MEASure:RIPPle                                       #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <28>
MEASure:RISetime                                     #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <11>
MEASure:SCRatch                                      #0251  SET 003A7E8C
MEASure:SDEViation                                   #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <18>
MEASure:SETup                                        #0241                GET 003A78A0
MEASure:SHOW                                         #0252  SET 003A7EAC  GET 003A7ED0  P1_BoolNrf
MEASure:SOURce                                       #0244  SET 003A79AC  GET 003A79D0  P0_008A2BE4
MEASure:STATistics                                   #0256  SET 003A7F68  GET 003A7F88  P0_008A2DC8
MEASure:STATistics:DISPlay                           #0257  SET 003A7FA4  GET 003A7FC8  P1_BoolNrf
MEASure:STATistics:INCRement                         #0259  SET 003A7FFC
MEASure:STATistics:MCOunt                            #0261  SET 003A8048  GET 003A8064  P0_008A2E24
MEASure:STATistics:RESet                             #0258  SET 003A7FEC
MEASure:STATistics:RSDeviation                       #0260  SET 003A8010  GET 003A8034  P1_BoolNrf
MEASure:TDELta                                       #0191  SET 003A6AEC  GET 003A6AFC               <4>
MEASure:TEDGe                                        #0253                GET 003A7EE4
MEASure:THResholds                                   #0269  SET 003A8518  GET 003A8524  P0_008A2D84
MEASure:TMAX                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <15>
MEASure:TMIN                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <16>
MEASure:TRESponse                                    #0262  SET 003A8070  GET 003A8090  P0_008A2BE4  <30>
MEASure:TSTArt                                       #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <0>
MEASure:TSTOp                                        #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <1>
MEASure:TVALue                                       #0245                GET 003A79E0
MEASure:TVOLt                                        #0245                GET 003A79E0
MEASure:UPPer                                        #0270  SET 003A8530  GET 003A8540  P1_Float64   <0>
MEASure:VAMPlitude                                   #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <3>
MEASure:VAVerage                                     #0246  SET 003A7A38  GET 003A7A70  P0_008A283C
MEASure:VBASe                                        #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <5>
MEASure:VDELta                                       #0191  SET 003A6AEC  GET 003A6AFC               <5>
MEASure:VMAX                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <1>
MEASure:VMIN                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <2>
MEASure:VPP                                          #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <0>
MEASure:VRATio                                       #0248  SET 003A7B58  GET 003A7BC8  P0_008A283C
MEASure:VRMS                                         #0249  SET 003A7C44  GET 003A7CB4  P0_008A29EC
MEASure:VSTArt                                       #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <2>
MEASure:VSTOp                                        #0191  SET 003A6AEC  GET 003A6AFC  P1_Float64   <3>
MEASure:VTIMe                                        #0254                GET 003A7F10
MEASure:VTOP                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <4>
MEASure:WINDow                                       #0271  SET 003A8560  GET 003A8584  P0_008A2E00
MEASure:XMAX                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <15>
MEASure:XMIN                                         #0242  SET 003A78B4  GET 003A78D4  P0_008A2BE4  <16>
MESSage:CLEAR                                        #0874  SET 003B0080
MESSage:SHOW                                         #0873  SET 003B0068  GET 003B0074  P1_String
MTE                                                  #0289  SET 003A89E8  GET 003A8A0C  P1_Int16
MTEE                                                 #0289  SET 003A89E8  GET 003A8A0C  P1_Int16
MTEENABLE                                            #0289  SET 003A89E8  GET 003A8A0C  P1_Int16
MTERegister:CONDition                                #0291                GET 003A8A54
MTERegister:EVENt                                    #0290                GET 003A8A30
MTESt:AFIT                                           #0235  SET 003A785C                P0_008A282C
MTESt:ALIGNFIT                                       #0235  SET 003A785C                P0_008A282C
MTESt:ALL                                            #0204  SET 003A6E54  GET 003A6E98  P1_BoolNrf
MTESt:AMASk:CREate                                   #0205  SET 003A6ED8
MTESt:AMASk:SAVE                                     #0323  SET 003A90E8                P1_Int32
MTESt:AMASk:SOURce                                   #0202  SET 003A6DC4  GET 003A6E08  P0_008A4DAC
MTESt:AMASk:STORe                                    #0323  SET 003A90E8                P1_Int32
MTESt:AMASk:UNITs                                    #0206  SET 003A6F14  GET 003A6F58  P0_008A27F0
MTESt:AMASk:XDELta                                   #0207  SET 003A6F64  GET 003A6F70  P1_Float64
MTESt:AMASk:YDELta                                   #0208  SET 003A6F7C  GET 003A6F88  P1_Float64
MTESt:AVERage                                        #0227  SET 003A7728  GET 003A7734  P1_BoolNrf
MTESt:AVERage:COUNt                                  #0025  SET 003A4428  GET 003A444C  P0_008A1D90
MTESt:CHANnel                                        #0229                GET 003A778C
MTESt:COUNt:FWAVeforms                               #0209                GET 003A6F94
MTESt:COUNt:RESet                                    #0211  SET 003A6FD4
MTESt:COUNt:TIME                                     #0212                GET 003A6FE4
MTESt:COUNt:WAVeforms                                #0210                GET 003A6FB8
MTESt:DATA                                           #0197  SET 003A6BF0  GET 003A6BF4  P1_FileDef
MTESt:DELete                                         #0198  SET 003A6C2C  GET 003A6C70
MTESt:ENABle                                         #0199  SET 003A6CB0  GET 003A6CF4  P1_BoolNrf
MTESt:ISENabled                                      #0230                GET 003A77B4
MTESt:LOCK                                           #0200  SET 003A6D34  GET 003A6D78  P1_BoolNrf
MTESt:NREGions                                       #0201                GET 003A6D84
MTESt:RMODe                                          #0213  SET 003A7024  GET 003A7068  P0_008A2808
MTESt:RMODe:FACTion:ENABle                           #0217  SET 003A7234  GET 003A7278  P1_BoolNrf
MTESt:RMODe:FACTion:MEASure                          #0221  SET 003A7444  GET 003A7488  P1_BoolNrf
MTESt:RMODe:FACTion:PRINt                            #0218  SET 003A72B8  GET 003A72FC  P1_BoolNrf
MTESt:RMODe:FACTion:SAVE                             #0219  SET 003A733C  GET 003A7380  P1_BoolNrf
MTESt:RMODe:FACTion:STOP                             #0220  SET 003A73C0  GET 003A7404  P1_BoolNrf
MTESt:RMODe:SIGMa                                    #0215  SET 003A712C  GET 003A7170  P1_Float64
MTESt:RMODe:TIME                                     #0214  SET 003A70A8  GET 003A70EC  P1_Float64
MTESt:RMODe:WAVeforms                                #0216  SET 003A71B0  GET 003A71F4  P1_Float64
MTESt:RUMode                                         #0228  SET 003A7740  GET 003A7780  P0_008A2808
MTESt:RUMode:SOFailure                               #0220  SET 003A73C0  GET 003A7404  P1_BoolNrf
MTESt:SCALe:BIND                                     #0222  SET 003A74C8  GET 003A750C  P1_BoolNrf
MTESt:SCALe:X1                                       #0223  SET 003A754C  GET 003A7590  P1_Float64
MTESt:SCALe:XDELta                                   #0224  SET 003A75D0  GET 003A7614  P1_Float64
MTESt:SCALe:Y1                                       #0225  SET 003A7654  GET 003A7698  P1_Float64
MTESt:SCALe:Y2                                       #0226  SET 003A76D8  GET 003A771C  P1_Float64
MTESt:SETup                                          #0196                GET 003A6BDC
MTESt:SOURce                                         #0202  SET 003A6DC4  GET 003A6E08  P0_008A4DAC
MTESt:STARt                                          #0295  SET 003A8C5C                             <0>
MTESt:STOP                                           #0295  SET 003A8C5C                             <1>
MTESt:TITLe                                          #0203                GET 003A6E14
MTESt:TRIGger:SOURce                                 #0689  SET 003AED84  GET 003AEDA8  P0_008A439C
MTESt:TSEQuence                                      #0231                GET 003A77CC
MTESt:TSEQuence:CAN:HIGH                             #0237  SET 003A7880                P1_Int32
MTESt:TSEQuence:CAN:LOW                              #0238  SET 003A788C                P1_Int32
MTESt:TSEQuence:CODelay                              #0232  SET 003A77D8  GET 003A77E4  P1_BoolNrf
MTESt:TSEQuence:DLOGger                              #0239  SET 003A7898
MTESt:TSEQuence:FLEXray:TP1                          #0234  SET 003A7838                P1_Int32
MTESt:TSEQuence:FLEXray:TP4                          #0233  SET 003A77F0                P1_Int32
MTESt:TSEQuence:FSWeep                               #0240  SET 003A789C
MTESt:TSEQuence:M1553                                #0236  SET 003A786C                P1_Float64
OPC                                                  #0005  SET 003A4200  GET 003A4208
OPEE                                                 #0280  SET 003A8838  GET 003A885C  P1_Int16
OPERegister:CONDition                                #0282                GET 003A88A4
OPERegister:EVENt                                    #0281                GET 003A8880
OPT                                                  #0006                GET 003A4214
OVLRegister:EVENt                                    #0293                GET 003A8AC0
OVLenable                                            #0292  SET 003A8A78  GET 003A8A9C  P1_Int16
PEek                                                 #0304                GET 003A8D3C
PO                                                   #0305  SET 003A8D9C                P1_UInt32
POD1:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
POD1:SETup                                           #0090                GET 003A5218
POD1:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
POD1:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
POD2:DISPlay                                         #0091  SET 003A522C  GET 003A523C  P1_BoolNrf
POD2:SETup                                           #0090                GET 003A5218
POD2:SIZE                                            #0094  SET 003A529C  GET 003A52C0  P0_008A2090
POD2:THReshold                                       #0095  SET 003A52D4  GET 003A5314  P0_008A2070
POKE                                                 #0305  SET 003A8D9C                P1_UInt32
POWer:AC:PRESENt                                     #0721                GET 003AF2D0
POWer:ANALysis                                       #0938  SET 003B1378  GET 003B13BC  P0_008A4E20
POWer:BACKLight                                      #0720  SET 003AF2A4  GET 003AF2C4  P0_008A506C
POWer:CLResponse                                     #0040                GET 003A47BC               <1>
POWer:CLResponse:APPLy                               #0041  SET 003A47D0
POWer:CLResponse:DATA                                #0042                GET 003A47D8
POWer:CLResponse:ENABle                              #0043  SET 003A4808  GET 003A482C  P1_BoolNrf
POWer:CLResponse:FREQuency:MAXimum                   #0045  SET 003A4898  GET 003A48BC  P1_Float64
POWer:CLResponse:FREQuency:MINimum                   #0044  SET 003A4850  GET 003A4874  P1_Float64
POWer:CLResponse:FREQuency:MODE                      #0047  SET 003A4928  GET 003A494C  P0_008A1E74
POWer:CLResponse:FREQuency:SINGle                    #0046  SET 003A48E0  GET 003A4904  P1_Float64
POWer:CLResponse:FREQuency:STARt                     #0044  SET 003A4850  GET 003A4874  P1_Float64
POWer:CLResponse:FREQuency:STOP                      #0045  SET 003A4898  GET 003A48BC  P1_Float64
POWer:CLResponse:PPDecade                            #0051  SET 003A4A60  GET 003A4A84  P0_008A1D90
POWer:CLResponse:RUN                                 #0041  SET 003A47D0
POWer:CLResponse:SOURce:INPut                        #0048  SET 003A4970  GET 003A4994  P0_008A4DAC
POWer:CLResponse:SOURce:OUTPut                       #0049  SET 003A49B8  GET 003A49DC  P0_008A4DAC
POWer:CLResponse:SWEep:POINts                        #0052  SET 003A4AA8  GET 003A4ACC  P0_008A1D90
POWer:CLResponse:TRACe                               #0050  SET 003A49F0  GET 003A4A40  P0_008A1ED0
POWer:CLResponse:WGEN:LOAD                           #0054  SET 003A4B60  GET 003A4B84  P0_008A4B9C
POWer:CLResponse:WGEN:VOLTage                        #0053  SET 003A4AE0  GET 003A4B28  P1_Float64
POWer:DESKew                                         #0971  SET 003B20AC
POWer:EFFiciency:APPLy                               #0973  SET 003B2138
POWer:EFFiciency:TYPE                                #0972  SET 003B20E8  GET 003B212C  P0_008A4FA4
POWer:ENABle                                         #0937  SET 003B12F4  GET 003B1338  P1_BoolNrf
POWer:HARMonics:APPLy                                #0961  SET 003B1EA8
POWer:HARMonics:DATA                                 #0970                GET 003B2074
POWer:HARMonics:DISPlay                              #0964  SET 003B1FE8  GET 003B202C  P0_008A4EB4
POWer:HARMonics:FAILcount                            #0968                GET 003B205C
POWer:HARMonics:LINe                                 #0962  SET 003B1EE0  GET 003B1F24  P0_008A4E70
POWer:HARMonics:POWerfactor                          #0966                GET 003B2044
POWer:HARMonics:RUNCount                             #0969                GET 003B2068
POWer:HARMonics:STANdard                             #0963  SET 003B1F64  GET 003B1FA8  P0_008A4E90
POWer:HARMonics:STATus                               #0965                GET 003B2038
POWer:HARMonics:THD                                  #0967                GET 003B2050
POWer:INRush:APPLy                                   #0988  SET 003B251C
POWer:INRush:EXIT                                    #0990  SET 003B2524
POWer:INRush:NEXT                                    #0989  SET 003B2520
POWer:MODulation:APPLy                               #0975  SET 003B2140
POWer:MODulation:SOURce                              #0976  SET 003B2178  GET 003B21BC  P0_008A4EF4
POWer:MODulation:TYPE                                #0977  SET 003B21C8  GET 003B21D4  P0_008A4F0C
POWer:ONOFf:APPLy                                    #0997  SET 003B26C0
POWer:ONOFf:EXIT                                     #1000  SET 003B274C
POWer:ONOFf:NEXT                                     #0999  SET 003B2748
POWer:ONOFf:TEST                                     #0998  SET 003B26F8  GET 003B273C  P1_BoolNrf
POWer:PSRR                                           #0040                GET 003A47BC               <0>
POWer:PSRR:APPLy                                     #0041  SET 003A47D0
POWer:PSRR:DATA                                      #0042                GET 003A47D8
POWer:PSRR:ENABle                                    #0043  SET 003A4808  GET 003A482C  P1_BoolNrf
POWer:PSRR:FREQuency:MAXimum                         #0045  SET 003A4898  GET 003A48BC  P1_Float64
POWer:PSRR:FREQuency:MINimum                         #0044  SET 003A4850  GET 003A4874  P1_Float64
POWer:PSRR:FREQuency:MODE                            #0047  SET 003A4928  GET 003A494C  P0_008A1E74
POWer:PSRR:FREQuency:SINGle                          #0046  SET 003A48E0  GET 003A4904  P1_Float64
POWer:PSRR:FREQuency:STARt                           #0044  SET 003A4850  GET 003A4874  P1_Float64
POWer:PSRR:FREQuency:STOP                            #0045  SET 003A4898  GET 003A48BC  P1_Float64
POWer:PSRR:PPDecade                                  #0051  SET 003A4A60  GET 003A4A84  P0_008A1D90
POWer:PSRR:RUN                                       #0041  SET 003A47D0
POWer:PSRR:SOURce:INPut                              #0048  SET 003A4970  GET 003A4994  P0_008A4DAC
POWer:PSRR:SOURce:OUTPut                             #0049  SET 003A49B8  GET 003A49DC  P0_008A4DAC
POWer:PSRR:SWEep:POINts                              #0052  SET 003A4AA8  GET 003A4ACC  P0_008A1D90
POWer:PSRR:TRACe                                     #0050  SET 003A49F0  GET 003A4A40  P0_008A1ED0
POWer:PSRR:WGEN:LOAD                                 #0054  SET 003A4B60  GET 003A4B84  P0_008A4B9C
POWer:PSRR:WGEN:VOLTage                              #0053  SET 003A4AE0  GET 003A4B28  P1_Float64
POWer:QUALity:APPLy                                  #0978  SET 003B21E0
POWer:QUALity:TYPE                                   #0979  SET 003B2218  GET 003B225C  P0_008A4F54
POWer:RIPPle:APPLy                                   #0974  SET 003B213C
POWer:SIGNals:AUTosetup                              #0939  SET 003B13C8                P0_008A4E20
POWer:SIGNals:CYCLes:EFFiciency                      #0944  SET 003B1618  GET 003B165C  P1_Int32
POWer:SIGNals:CYCLes:HARMonics                       #0943  SET 003B1594  GET 003B15D8  P1_Int32
POWer:SIGNals:CYCLes:QUALity                         #0942  SET 003B1510  GET 003B1554  P1_Int32
POWer:SIGNals:DURation:EFFiciency                    #0948  SET 003B1828  GET 003B186C  P1_Float64
POWer:SIGNals:DURation:MODulation                    #0946  SET 003B1720  GET 003B1764  P1_Float64
POWer:SIGNals:DURation:ONOFf:OFF                     #0950  SET 003B1930  GET 003B1974  P1_Float64
POWer:SIGNals:DURation:ONOFf:ON                      #0949  SET 003B18AC  GET 003B18F0  P1_Float64
POWer:SIGNals:DURation:RIPPle                        #0947  SET 003B17A4  GET 003B17E8  P1_Float64
POWer:SIGNals:DURation:TRANsient                     #0945  SET 003B169C  GET 003B16E0  P1_Float64
POWer:SIGNals:IEXPected                              #0940  SET 003B1408  GET 003B144C  P1_Float64
POWer:SIGNals:OVERshoot                              #0941  SET 003B148C  GET 003B14D0  P1_Int32
POWer:SIGNals:SOURce:CURR1                           #0959  SET 003B1DD4  GET 003B1E18  P0_008A4DAC
POWer:SIGNals:SOURce:CURR2                           #0960  SET 003B1E58  GET 003B1E9C  P0_008A4DAC
POWer:SIGNals:SOURce:CURRENT1                        #0959  SET 003B1DD4  GET 003B1E18  P0_008A4DAC
POWer:SIGNals:SOURce:CURRENT2                        #0960  SET 003B1E58  GET 003B1E9C  P0_008A4DAC
POWer:SIGNals:SOURce:VOLT1                           #0957  SET 003B1CCC  GET 003B1D10  P0_008A4DAC
POWer:SIGNals:SOURce:VOLT2                           #0958  SET 003B1D50  GET 003B1D94  P0_008A4DAC
POWer:SIGNals:SOURce:VOLTAGE1                        #0957  SET 003B1CCC  GET 003B1D10  P0_008A4DAC
POWer:SIGNals:SOURce:VOLTAGE2                        #0958  SET 003B1D50  GET 003B1D94  P0_008A4DAC
POWer:SIGNals:VMAXimum:INRush                        #0951  SET 003B19B4  GET 003B19F8  P1_Float64
POWer:SIGNals:VMAXimum:ONOFf:OFF                     #0953  SET 003B1ABC  GET 003B1B00  P1_Float64
POWer:SIGNals:VMAXimum:ONOFf:ON                      #0952  SET 003B1A38  GET 003B1A7C  P1_Float64
POWer:SIGNals:VSTeady:ONOFf:OFF                      #0956  SET 003B1C48  GET 003B1C8C  P1_Float64
POWer:SIGNals:VSTeady:ONOFf:ON                       #0955  SET 003B1BC4  GET 003B1C08  P1_Float64
POWer:SIGNals:VSTeady:TRANsient                      #0954  SET 003B1B40  GET 003B1B84  P1_Float64
POWer:SLEW:APPLy                                     #0980  SET 003B2268
POWer:SLEW:SOURce                                    #0981  SET 003B226C  GET 003B2278  P0_008A4EF4
POWer:SWITch:APPLy                                   #0982  SET 003B2284
POWer:SWITch:CONDuction                              #0985  SET 003B23C4  GET 003B2408  P0_008A4F84
POWer:SWITch:IREFerence                              #0984  SET 003B2340  GET 003B2384  P1_Int32
POWer:SWITch:RDS                                     #0986  SET 003B2448  GET 003B248C  P1_Float64
POWer:SWITch:VCE                                     #0987  SET 003B24CC  GET 003B2510  P1_Float64
POWer:SWITch:VREFerence                              #0983  SET 003B22BC  GET 003B2300  P1_Int32
POWer:TRANsient:APPLy                                #0991  SET 003B2528
POWer:TRANsient:EXIT                                 #0993  SET 003B2530
POWer:TRANsient:IINitial                             #0994  SET 003B2568  GET 003B25AC  P1_Float64
POWer:TRANsient:INEW                                 #0995  SET 003B25EC  GET 003B2630  P1_Float64
POWer:TRANsient:NEXT                                 #0992  SET 003B252C
POWer:TRANsient:PROMpt                               #0996  SET 003B2670  GET 003B26B4  P1_BoolNrf
PRINt                                                #0294  SET 003A8AD4  GET 003A8B98  P0_008A2E34
PWRRegister:CONDition                                #0288                GET 003A89C4
PWRRegister:EVENt                                    #0287                GET 003A89A0
PWRenable                                            #0286  SET 003A8958  GET 003A897C  P1_Int16
RCL                                                  #0007  SET 003A4220                P1_Int32
REBoot                                               #0306  SET 003A8E14
REC:ARBitrary:STARt                                  #0311  SET 003A8EA8                P1_Int32
REC:FILename                                         #0313  SET 003A8F24  GET 003A8F30  P1_String
REC:MASK:STARt                                       #0308  SET 003A8E44                P1_Int32
REC:PWD                                              #0314  SET 003A8F3C  GET 003A8F48  P1_String
REC:SETup                                            #0307                GET 003A8E2C
REC:SETup:STARt                                      #0309  SET 003A8E64                P1_Int32
REC:WMEM1:STARt                                      #0310  SET 003A8E84                P1_Int32
REC:WMEM2:STARt                                      #0310  SET 003A8E84                P1_Int32
REC:WMEM3:STARt                                      #0310  SET 003A8E84                P1_Int32
REC:WMEM4:STARt                                      #0310  SET 003A8E84                P1_Int32
REC:WMEMORY1:STARt                                   #0310  SET 003A8E84                P1_Int32
REC:WMEMORY2:STARt                                   #0310  SET 003A8E84                P1_Int32
REC:WMEMORY3:STARt                                   #0310  SET 003A8E84                P1_Int32
REC:WMEMORY4:STARt                                   #0310  SET 003A8E84                P1_Int32
RECA:ARBitrary:STARt                                 #0311  SET 003A8EA8                P1_Int32
RECA:FILename                                        #0313  SET 003A8F24  GET 003A8F30  P1_String
RECA:MASK:STARt                                      #0308  SET 003A8E44                P1_Int32
RECA:PWD                                             #0314  SET 003A8F3C  GET 003A8F48  P1_String
RECA:SETup                                           #0307                GET 003A8E2C
RECA:SETup:STARt                                     #0309  SET 003A8E64                P1_Int32
RECA:WMEM1:STARt                                     #0310  SET 003A8E84                P1_Int32
RECA:WMEM2:STARt                                     #0310  SET 003A8E84                P1_Int32
RECA:WMEM3:STARt                                     #0310  SET 003A8E84                P1_Int32
RECA:WMEM4:STARt                                     #0310  SET 003A8E84                P1_Int32
RECA:WMEMORY1:STARt                                  #0310  SET 003A8E84                P1_Int32
RECA:WMEMORY2:STARt                                  #0310  SET 003A8E84                P1_Int32
RECA:WMEMORY3:STARt                                  #0310  SET 003A8E84                P1_Int32
RECA:WMEMORY4:STARt                                  #0310  SET 003A8E84                P1_Int32
RECALL:ARBitrary:STARt                               #0311  SET 003A8EA8                P1_Int32
RECALL:FILename                                      #0313  SET 003A8F24  GET 003A8F30  P1_String
RECALL:MASK:STARt                                    #0308  SET 003A8E44                P1_Int32
RECALL:PWD                                           #0314  SET 003A8F3C  GET 003A8F48  P1_String
RECALL:SETup                                         #0307                GET 003A8E2C
RECALL:SETup:STARt                                   #0309  SET 003A8E64                P1_Int32
RECALL:WMEM1:STARt                                   #0310  SET 003A8E84                P1_Int32
RECALL:WMEM2:STARt                                   #0310  SET 003A8E84                P1_Int32
RECALL:WMEM3:STARt                                   #0310  SET 003A8E84                P1_Int32
RECALL:WMEM4:STARt                                   #0310  SET 003A8E84                P1_Int32
RECALL:WMEMORY1:STARt                                #0310  SET 003A8E84                P1_Int32
RECALL:WMEMORY2:STARt                                #0310  SET 003A8E84                P1_Int32
RECALL:WMEMORY3:STARt                                #0310  SET 003A8E84                P1_Int32
RECALL:WMEMORY4:STARt                                #0310  SET 003A8E84                P1_Int32
RST                                                  #0009  SET 003A4238
RUN                                                  #0295  SET 003A8C5C                             <0>
SAV                                                  #0008  SET 003A422C                P1_Int32
SAV:ARBitrary:STARt                                  #0333  SET 003A92A0                P1_Int32
SAV:FILename                                         #0313  SET 003A8F24  GET 003A8F30  P1_String
SAV:IMAGe:AREA                                       #0316  SET 003A8F80  GET 003A8FA4  P0_008A33D8
SAV:IMAGe:FACTors                                    #0317  SET 003A8FC8  GET 003A8FEC  P1_BoolNrf
SAV:IMAGe:FILEFormat                                 #0318  SET 003A9000  GET 003A900C  P0_008A33F0
SAV:IMAGe:FORMat                                     #0318  SET 003A9000  GET 003A900C  P0_008A33F0
SAV:IMAGe:IGColors                                   #0319  SET 003A9028  GET 003A904C  P1_BoolNrf
SAV:IMAGe:INKSaver                                   #0319  SET 003A9028  GET 003A904C  P1_BoolNrf
SAV:IMAGe:PALette                                    #0320  SET 003A9070  GET 003A9094  P0_008A345C
SAV:IMAGe:STARt                                      #0315  SET 003A8F54                P1_String
SAV:LISTer:STARt                                     #0321  SET 003A90A8                P1_Int32
SAV:MASK:STARt                                       #0323  SET 003A90E8                P1_Int32
SAV:MULTi:STARt                                      #0327  SET 003A9190                P1_Int32
SAV:POWer:STARt                                      #0322  SET 003A90C8                P1_Int32
SAV:PWD                                              #0314  SET 003A8F3C  GET 003A8F48  P1_String
SAV:SETup                                            #0312                GET 003A8F0C
SAV:SETup:STARt                                      #0324  SET 003A9108                P1_Int32
SAV:WAVeform:FILEFormat                              #0329  SET 003A91CC  GET 003A91D8  P0_008A3420
SAV:WAVeform:FORMat                                  #0329  SET 003A91CC  GET 003A91D8  P0_008A3420
SAV:WAVeform:LENGth                                  #0330  SET 003A91F4  GET 003A9204  P0_008A1D90
SAV:WAVeform:LENGth:MAX                              #0331  SET 003A9220  GET 003A9244  P1_BoolNrf
SAV:WAVeform:SEGMented                               #0332  SET 003A9268  GET 003A928C  P0_008A3444
SAV:WAVeform:STARt                                   #0328  SET 003A91B0                P1_String
SAV:WMEMory:SOURce                                   #0326  SET 003A9158  GET 003A917C  P0_008A4CD8
SAV:WMEMory:STARt                                    #0325  SET 003A9128                P1_Int32
SAVE:ARBitrary:STARt                                 #0333  SET 003A92A0                P1_Int32
SAVE:FILename                                        #0313  SET 003A8F24  GET 003A8F30  P1_String
SAVE:IMAGe:AREA                                      #0316  SET 003A8F80  GET 003A8FA4  P0_008A33D8
SAVE:IMAGe:FACTors                                   #0317  SET 003A8FC8  GET 003A8FEC  P1_BoolNrf
SAVE:IMAGe:FILEFormat                                #0318  SET 003A9000  GET 003A900C  P0_008A33F0
SAVE:IMAGe:FORMat                                    #0318  SET 003A9000  GET 003A900C  P0_008A33F0
SAVE:IMAGe:IGColors                                  #0319  SET 003A9028  GET 003A904C  P1_BoolNrf
SAVE:IMAGe:INKSaver                                  #0319  SET 003A9028  GET 003A904C  P1_BoolNrf
SAVE:IMAGe:PALette                                   #0320  SET 003A9070  GET 003A9094  P0_008A345C
SAVE:IMAGe:STARt                                     #0315  SET 003A8F54                P1_String
SAVE:LISTer:STARt                                    #0321  SET 003A90A8                P1_Int32
SAVE:MASK:STARt                                      #0323  SET 003A90E8                P1_Int32
SAVE:MULTi:STARt                                     #0327  SET 003A9190                P1_Int32
SAVE:POWer:STARt                                     #0322  SET 003A90C8                P1_Int32
SAVE:PWD                                             #0314  SET 003A8F3C  GET 003A8F48  P1_String
SAVE:SETup                                           #0312                GET 003A8F0C
SAVE:SETup:STARt                                     #0324  SET 003A9108                P1_Int32
SAVE:WAVeform:FILEFormat                             #0329  SET 003A91CC  GET 003A91D8  P0_008A3420
SAVE:WAVeform:FORMat                                 #0329  SET 003A91CC  GET 003A91D8  P0_008A3420
SAVE:WAVeform:LENGth                                 #0330  SET 003A91F4  GET 003A9204  P0_008A1D90
SAVE:WAVeform:LENGth:MAX                             #0331  SET 003A9220  GET 003A9244  P1_BoolNrf
SAVE:WAVeform:SEGMented                              #0332  SET 003A9268  GET 003A928C  P0_008A3444
SAVE:WAVeform:STARt                                  #0328  SET 003A91B0                P1_String
SAVE:WMEMory:SOURce                                  #0326  SET 003A9158  GET 003A917C  P0_008A4CD8
SAVE:WMEMory:STARt                                   #0325  SET 003A9128                P1_Int32
SBUS1:A429:AUTosetup                                 #0443  SET 003AB9F0
SBUS1:A429:BASe                                      #0442  SET 003AB96C  GET 003AB9B0  P0_008A36F4
SBUS1:A429:BAUDrate                                  #0447  SET 003ABB84  GET 003ABBCC  P1_Int32
SBUS1:A429:COUNt:ERRor                               #0456                GET 003ABE3C
SBUS1:A429:COUNt:RESet                               #0455  SET 003ABE2C
SBUS1:A429:COUNt:WORD                                #0457                GET 003ABE4C
SBUS1:A429:FORMat                                    #0445  SET 003ABAB0  GET 003ABAF4  P0_008A3AC8
SBUS1:A429:SIGNal                                    #0448  SET 003ABC0C  GET 003ABC50  P0_008A3B08
SBUS1:A429:SOURce                                    #0444  SET 003ABA2C  GET 003ABA70  P0_008A439C
SBUS1:A429:SPEed                                     #0446  SET 003ABB34  GET 003ABB78  P0_008A3AE8
SBUS1:A429:TRIGger:LABel                             #0450  SET 003ABCE0  GET 003ABD40  P1_Int32
SBUS1:A429:TRIGger:PATTern:DATA                      #0452  SET 003ABDBC  GET 003ABDCC  P1_String
SBUS1:A429:TRIGger:PATTern:SDI                       #0453  SET 003ABDDC  GET 003ABDEC  P1_String
SBUS1:A429:TRIGger:PATTern:SSM                       #0454  SET 003ABDFC  GET 003ABE0C  P1_String
SBUS1:A429:TRIGger:RANGe                             #0451  SET 003ABD4C  GET 003ABDA8  P1_Int32
SBUS1:A429:TRIGger:TYPE                              #0449  SET 003ABC90  GET 003ABCD4  P0_008A3A6C
SBUS1:CAN:COUNt:ERRor                                #0347                GET 003A96B0
SBUS1:CAN:COUNt:OVERload                             #0348                GET 003A96C0
SBUS1:CAN:COUNt:RESet                                #0346  SET 003A96A8
SBUS1:CAN:COUNt:TOTal                                #0349                GET 003A96D0
SBUS1:CAN:COUNt:UTILization                          #0350                GET 003A96E0
SBUS1:CAN:SAMP                                       #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS1:CAN:SAMPLEPOINT                                #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS1:CAN:SAMPlelocation                             #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS1:CAN:SIGNal:BAUDrate                            #0343  SET 003A955C  GET 003A95A4  P1_Int32
SBUS1:CAN:SIGNal:DEFinition                          #0344  SET 003A95E0  GET 003A9620  P0_008A3480
SBUS1:CAN:SOURce                                     #0345  SET 003A965C  GET 003A969C  P0_008A439C
SBUS1:CAN:TRIGger                                    #0337  SET 003A93A8  GET 003A93E8  P0_008A34B8
SBUS1:CAN:TRIGger:PATTern:DATA                       #0338  SET 003A93F4  GET 003A9404  P1_String
SBUS1:CAN:TRIGger:PATTern:DATA:LENGth                #0339  SET 003A9448  GET 003A948C  P0_008A1D90
SBUS1:CAN:TRIGger:PATTern:ID                         #0340  SET 003A9498  GET 003A94A8  P1_String
SBUS1:CAN:TRIGger:PATTern:ID:MODE                    #0341  SET 003A94EC  GET 003A9530  P0_008A3B70
SBUS1:DISPlay                                        #0335  SET 003A92D4  GET 003A92E4  P1_BoolNrf
SBUS1:FLEXray:AUTosetup                              #0355  SET 003A98C8
SBUS1:FLEXray:BAUDrate                               #0353  SET 003A97F0  GET 003A9800  P1_Int32
SBUS1:FLEXray:CHANnel                                #0354  SET 003A9844  GET 003A9888  P0_008A3798
SBUS1:FLEXray:COUNt:ERRor                            #0357                GET 003A98F0
SBUS1:FLEXray:COUNt:NULL                             #0358                GET 003A98FC
SBUS1:FLEXray:COUNt:RESet                            #0356  SET 003A98E0
SBUS1:FLEXray:COUNt:SYNC                             #0360                GET 003A991C
SBUS1:FLEXray:COUNt:TOTal                            #0359                GET 003A990C
SBUS1:FLEXray:SOURce                                 #0352  SET 003A97A0  GET 003A97E4  P0_008A4DAC
SBUS1:FLEXray:TRIGger                                #0351  SET 003A9720  GET 003A9760  P0_008A34FC
SBUS1:FLEXray:TRIGger:ERRor:TYPE                     #0368  SET 003A9BB8  GET 003A9BF8  P0_008A358C
SBUS1:FLEXray:TRIGger:EVENt:AUToset                  #0361  SET 003A9960
SBUS1:FLEXray:TRIGger:EVENt:BSS:ID                   #0363  SET 003A99EC  GET 003A9A10  P0_008A3F44
SBUS1:FLEXray:TRIGger:EVENt:TYPE                     #0362  SET 003A999C  GET 003A99E0  P0_008A351C
SBUS1:FLEXray:TRIGger:FRAMe:CCBase                   #0364  SET 003A9A54  GET 003A9A98  P0_008A1D90
SBUS1:FLEXray:TRIGger:FRAMe:CCRepetition             #0365  SET 003A9AA4  GET 003A9AC8  P0_008A3F44
SBUS1:FLEXray:TRIGger:FRAMe:ID                       #0367  SET 003A9B54  GET 003A9B78  P0_008A3F44
SBUS1:FLEXray:TRIGger:FRAMe:TYPE                     #0366  SET 003A9B08  GET 003A9B48  P0_008A3548
SBUS1:I2S:ALIGnment                                  #0425  SET 003AB284  GET 003AB2C4  P0_008A39B4
SBUS1:I2S:BASe                                       #0422  SET 003AB10C  GET 003AB150  P0_008A36F4
SBUS1:I2S:CLOCk:SLOPe                                #0433  SET 003AB658  GET 003AB698  P0_008A4320
SBUS1:I2S:RWIDth                                     #0424  SET 003AB208  GET 003AB248  P1_Int32
SBUS1:I2S:SOURce:CLOCk                               #0430  SET 003AB4E4  GET 003AB524  P0_008A439C
SBUS1:I2S:SOURce:DATA                                #0432  SET 003AB5DC  GET 003AB61C  P0_008A439C
SBUS1:I2S:SOURce:WSELect                             #0431  SET 003AB560  GET 003AB5A0  P0_008A439C
SBUS1:I2S:TRIGger                                    #0428  SET 003AB3F8  GET 003AB438  P0_008A39EC
SBUS1:I2S:TRIGger:AUDio                              #0427  SET 003AB37C  GET 003AB3BC  P0_008A3BE4
SBUS1:I2S:TRIGger:PATTern:DATA                       #0435  SET 003AB6C4  GET 003AB6D4  P1_String
SBUS1:I2S:TRIGger:PATTern:FORMat                     #0434  SET 003AB6A4  GET 003AB6B4  P0_008A3D10
SBUS1:I2S:TRIGger:RANGe                              #0429  SET 003AB444  GET 003AB4A0  P1_Int32
SBUS1:I2S:TWIDth                                     #0423  SET 003AB18C  GET 003AB1CC  P1_Int32
SBUS1:I2S:WSLow                                      #0426  SET 003AB300  GET 003AB340  P0_008A39D4
SBUS1:IIC:ASIZe                                      #0369  SET 003A9C38  GET 003A9C7C  P0_008A3768
SBUS1:IIC:SOURce:CLOCk                               #0373  SET 003A9DF0  GET 003A9E30  P0_008A439C
SBUS1:IIC:SOURce:DATA                                #0374  SET 003A9E6C  GET 003A9EAC  P0_008A439C
SBUS1:IIC:TRIGger:PATTern:ADDRess                    #0370  SET 003A9C88  GET 003A9CE4  P1_Int32
SBUS1:IIC:TRIGger:PATTern:DAT2                       #0372  SET 003A9D58  GET 003A9DB4  P1_Int32
SBUS1:IIC:TRIGger:PATTern:DATA                       #0371  SET 003A9CF0  GET 003A9D4C  P1_Int32
SBUS1:IIC:TRIGger:PATTern:DATA2                      #0372  SET 003A9D58  GET 003A9DB4  P1_Int32
SBUS1:IIC:TRIGger:QUALifier                          #0375  SET 003A9EE8  GET 003A9F28  P0_008A3BC0
SBUS1:IIC:TRIGger:TYPE                               #0376  SET 003A9F64  GET 003A9FA4  P0_008A35AC
SBUS1:LIN:PARity                                     #0377  SET 003A9FE4  GET 003AA028  P1_BoolNrf
SBUS1:LIN:SAMP                                       #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS1:LIN:SAMPLELOCATION                             #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS1:LIN:SAMPLEPOINT                                #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS1:LIN:SIGNal:BAUDrate                            #0384  SET 003AA254  GET 003AA29C  P1_Int32
SBUS1:LIN:SIGNal:DEFinition                          #0388  SET 003AA39C  GET 003AA3DC  P0_008A3660
SBUS1:LIN:SOURce                                     #0381  SET 003AA16C  GET 003AA1AC  P0_008A439C
SBUS1:LIN:STANdard                                   #0382  SET 003AA1E8  GET 003AA228  P0_008A36AC
SBUS1:LIN:SYNCbreak                                  #0383  SET 003AA234  GET 003AA244  P1_Int16
SBUS1:LIN:TRIGger                                    #0378  SET 003AA064  GET 003AA0A4  P0_008A3680
SBUS1:LIN:TRIGger:ID                                 #0379  SET 003AA0B0  GET 003AA110  P1_Int32
SBUS1:LIN:TRIGger:PATTern:DATA                       #0386  SET 003AA2C8  GET 003AA2D8  P1_String
SBUS1:LIN:TRIGger:PATTern:DATA:LENGth                #0387  SET 003AA31C  GET 003AA360  P0_008A1D90
SBUS1:LIN:TRIGger:PATTern:FORMat                     #0385  SET 003AA2A8  GET 003AA2B8  P0_008A3D10
SBUS1:M1553:AUTosetup                                #0437  SET 003AB79C
SBUS1:M1553:BASe                                     #0436  SET 003AB718  GET 003AB75C  P0_008A36F4
SBUS1:M1553:SOURce                                   #0438  SET 003AB7D8  GET 003AB81C  P0_008A439C
SBUS1:M1553:TRIGger:PATTern:DATA                     #0441  SET 003AB918  GET 003AB928  P1_String
SBUS1:M1553:TRIGger:RTA                              #0439  SET 003AB828  GET 003AB888  P1_Int32
SBUS1:M1553:TRIGger:TYPE                             #0440  SET 003AB8C8  GET 003AB90C  P0_008A3A28
SBUS1:MODE                                           #0336  SET 003A9328  GET 003A936C  P0_008A3718
SBUS1:SETup                                          #0334                GET 003A92C0
SBUS1:SPI:BITorder                                   #0391  SET 003AA51C  GET 003AA560  P0_008A3780
SBUS1:SPI:CLOCk:SLOPe                                #0396  SET 003AA78C  GET 003AA7CC  P0_008A4320
SBUS1:SPI:CLOCk:TIMeout                              #0397  SET 003AA808  GET 003AA848  P1_Float64
SBUS1:SPI:FRAMing                                    #0389  SET 003AA418  GET 003AA458  P0_008A36C4
SBUS1:SPI:SOURce:CLOCk                               #0392  SET 003AA59C  GET 003AA5DC  P0_008A439C
SBUS1:SPI:SOURce:DATA                                #0393  SET 003AA618  GET 003AA658  P0_008A439C
SBUS1:SPI:SOURce:FRAMe                               #0395  SET 003AA710  GET 003AA750  P0_008A439C
SBUS1:SPI:SOURce:MISO                                #0394  SET 003AA694  GET 003AA6D4  P0_008A439C
SBUS1:SPI:SOURce:MOSI                                #0393  SET 003AA618  GET 003AA658  P0_008A439C
SBUS1:SPI:TRIGger:PATTern:DATA                       #0398  SET 003AA854  GET 003AA864  P1_String
SBUS1:SPI:TRIGger:PATTern:MISO:DATA                  #0400  SET 003AA8F0  GET 003AA900  P1_String
SBUS1:SPI:TRIGger:PATTern:MISO:WIDTh                 #0401  SET 003AA940  GET 003AA980  P1_Int32
SBUS1:SPI:TRIGger:PATTern:MOSI:DATA                  #0398  SET 003AA854  GET 003AA864  P1_String
SBUS1:SPI:TRIGger:PATTern:MOSI:WIDTh                 #0399  SET 003AA8A4  GET 003AA8E4  P1_Int32
SBUS1:SPI:TRIGger:PATTern:WIDTh                      #0399  SET 003AA8A4  GET 003AA8E4  P1_Int32
SBUS1:SPI:TRIGger:TYPE                               #0402  SET 003AA9BC  GET 003AA9FC  P0_008A36E8
SBUS1:SPI:WIDTh                                      #0390  SET 003AA498  GET 003AA4DC  P1_Int32
SBUS1:UART:BASe                                      #0403  SET 003AAA3C  GET 003AAA80  P0_008A36F4
SBUS1:UART:BAUDrate                                  #0413  SET 003AAD00  GET 003AAD48  P1_Int32
SBUS1:UART:BITorder                                  #0415  SET 003AAE00  GET 003AAE40  P0_008A3780
SBUS1:UART:COUNt:ERRor                               #0406                GET 003AAAE0
SBUS1:UART:COUNt:RESet                               #0405  SET 003AAAD0
SBUS1:UART:COUNt:RXFRames                            #0408                GET 003AAB00
SBUS1:UART:COUNt:TXFRames                            #0407                GET 003AAAF0
SBUS1:UART:FRAMing                                   #0404  SET 003AAA8C  GET 003AAAB0  P0_008A38E8
SBUS1:UART:PARity                                    #0412  SET 003AACB4  GET 003AACF4  P0_008A38F4
SBUS1:UART:POLarity                                  #0414  SET 003AAD84  GET 003AADC4  P0_008A3914
SBUS1:UART:SOURce:RX                                 #0410  SET 003AABBC  GET 003AABFC  P0_008A37B0
SBUS1:UART:SOURce:TX                                 #0409  SET 003AAB40  GET 003AAB80  P0_008A37B0
SBUS1:UART:TRIGger:BASe                              #0418  SET 003AAF74  GET 003AAFB4  P0_008A4298
SBUS1:UART:TRIGger:BURSt                             #0421  SET 003AB0A4  GET 003AB0C8  P0_008A39A0
SBUS1:UART:TRIGger:DATA                              #0419  SET 003AAFC0  GET 003AB01C  P1_Int32
SBUS1:UART:TRIGger:IDLe                              #0420  SET 003AB058  GET 003AB098  P1_Float64
SBUS1:UART:TRIGger:QUALifier                         #0417  SET 003AAEF8  GET 003AAF38  P0_008A397C
SBUS1:UART:TRIGger:TYPE                              #0416  SET 003AAE7C  GET 003AAEBC  P0_008A3920
SBUS1:UART:WIDTh                                     #0411  SET 003AAC38  GET 003AAC78  P0_008A1D90
SBUS1:VIEW                                           #0335  SET 003A92D4  GET 003A92E4  P1_BoolNrf
SBUS2:A429:AUTosetup                                 #0443  SET 003AB9F0
SBUS2:A429:BASe                                      #0442  SET 003AB96C  GET 003AB9B0  P0_008A36F4
SBUS2:A429:BAUDrate                                  #0447  SET 003ABB84  GET 003ABBCC  P1_Int32
SBUS2:A429:COUNt:ERRor                               #0456                GET 003ABE3C
SBUS2:A429:COUNt:RESet                               #0455  SET 003ABE2C
SBUS2:A429:COUNt:WORD                                #0457                GET 003ABE4C
SBUS2:A429:FORMat                                    #0445  SET 003ABAB0  GET 003ABAF4  P0_008A3AC8
SBUS2:A429:SIGNal                                    #0448  SET 003ABC0C  GET 003ABC50  P0_008A3B08
SBUS2:A429:SOURce                                    #0444  SET 003ABA2C  GET 003ABA70  P0_008A439C
SBUS2:A429:SPEed                                     #0446  SET 003ABB34  GET 003ABB78  P0_008A3AE8
SBUS2:A429:TRIGger:LABel                             #0450  SET 003ABCE0  GET 003ABD40  P1_Int32
SBUS2:A429:TRIGger:PATTern:DATA                      #0452  SET 003ABDBC  GET 003ABDCC  P1_String
SBUS2:A429:TRIGger:PATTern:SDI                       #0453  SET 003ABDDC  GET 003ABDEC  P1_String
SBUS2:A429:TRIGger:PATTern:SSM                       #0454  SET 003ABDFC  GET 003ABE0C  P1_String
SBUS2:A429:TRIGger:RANGe                             #0451  SET 003ABD4C  GET 003ABDA8  P1_Int32
SBUS2:A429:TRIGger:TYPE                              #0449  SET 003ABC90  GET 003ABCD4  P0_008A3A6C
SBUS2:CAN:COUNt:ERRor                                #0347                GET 003A96B0
SBUS2:CAN:COUNt:OVERload                             #0348                GET 003A96C0
SBUS2:CAN:COUNt:RESet                                #0346  SET 003A96A8
SBUS2:CAN:COUNt:TOTal                                #0349                GET 003A96D0
SBUS2:CAN:COUNt:UTILization                          #0350                GET 003A96E0
SBUS2:CAN:SAMP                                       #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS2:CAN:SAMPLEPOINT                                #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS2:CAN:SAMPlelocation                             #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS2:CAN:SIGNal:BAUDrate                            #0343  SET 003A955C  GET 003A95A4  P1_Int32
SBUS2:CAN:SIGNal:DEFinition                          #0344  SET 003A95E0  GET 003A9620  P0_008A3480
SBUS2:CAN:SOURce                                     #0345  SET 003A965C  GET 003A969C  P0_008A439C
SBUS2:CAN:TRIGger                                    #0337  SET 003A93A8  GET 003A93E8  P0_008A34B8
SBUS2:CAN:TRIGger:PATTern:DATA                       #0338  SET 003A93F4  GET 003A9404  P1_String
SBUS2:CAN:TRIGger:PATTern:DATA:LENGth                #0339  SET 003A9448  GET 003A948C  P0_008A1D90
SBUS2:CAN:TRIGger:PATTern:ID                         #0340  SET 003A9498  GET 003A94A8  P1_String
SBUS2:CAN:TRIGger:PATTern:ID:MODE                    #0341  SET 003A94EC  GET 003A9530  P0_008A3B70
SBUS2:DISPlay                                        #0335  SET 003A92D4  GET 003A92E4  P1_BoolNrf
SBUS2:FLEXray:AUTosetup                              #0355  SET 003A98C8
SBUS2:FLEXray:BAUDrate                               #0353  SET 003A97F0  GET 003A9800  P1_Int32
SBUS2:FLEXray:CHANnel                                #0354  SET 003A9844  GET 003A9888  P0_008A3798
SBUS2:FLEXray:COUNt:ERRor                            #0357                GET 003A98F0
SBUS2:FLEXray:COUNt:NULL                             #0358                GET 003A98FC
SBUS2:FLEXray:COUNt:RESet                            #0356  SET 003A98E0
SBUS2:FLEXray:COUNt:SYNC                             #0360                GET 003A991C
SBUS2:FLEXray:COUNt:TOTal                            #0359                GET 003A990C
SBUS2:FLEXray:SOURce                                 #0352  SET 003A97A0  GET 003A97E4  P0_008A4DAC
SBUS2:FLEXray:TRIGger                                #0351  SET 003A9720  GET 003A9760  P0_008A34FC
SBUS2:FLEXray:TRIGger:ERRor:TYPE                     #0368  SET 003A9BB8  GET 003A9BF8  P0_008A358C
SBUS2:FLEXray:TRIGger:EVENt:AUToset                  #0361  SET 003A9960
SBUS2:FLEXray:TRIGger:EVENt:BSS:ID                   #0363  SET 003A99EC  GET 003A9A10  P0_008A3F44
SBUS2:FLEXray:TRIGger:EVENt:TYPE                     #0362  SET 003A999C  GET 003A99E0  P0_008A351C
SBUS2:FLEXray:TRIGger:FRAMe:CCBase                   #0364  SET 003A9A54  GET 003A9A98  P0_008A1D90
SBUS2:FLEXray:TRIGger:FRAMe:CCRepetition             #0365  SET 003A9AA4  GET 003A9AC8  P0_008A3F44
SBUS2:FLEXray:TRIGger:FRAMe:ID                       #0367  SET 003A9B54  GET 003A9B78  P0_008A3F44
SBUS2:FLEXray:TRIGger:FRAMe:TYPE                     #0366  SET 003A9B08  GET 003A9B48  P0_008A3548
SBUS2:I2S:ALIGnment                                  #0425  SET 003AB284  GET 003AB2C4  P0_008A39B4
SBUS2:I2S:BASe                                       #0422  SET 003AB10C  GET 003AB150  P0_008A36F4
SBUS2:I2S:CLOCk:SLOPe                                #0433  SET 003AB658  GET 003AB698  P0_008A4320
SBUS2:I2S:RWIDth                                     #0424  SET 003AB208  GET 003AB248  P1_Int32
SBUS2:I2S:SOURce:CLOCk                               #0430  SET 003AB4E4  GET 003AB524  P0_008A439C
SBUS2:I2S:SOURce:DATA                                #0432  SET 003AB5DC  GET 003AB61C  P0_008A439C
SBUS2:I2S:SOURce:WSELect                             #0431  SET 003AB560  GET 003AB5A0  P0_008A439C
SBUS2:I2S:TRIGger                                    #0428  SET 003AB3F8  GET 003AB438  P0_008A39EC
SBUS2:I2S:TRIGger:AUDio                              #0427  SET 003AB37C  GET 003AB3BC  P0_008A3BE4
SBUS2:I2S:TRIGger:PATTern:DATA                       #0435  SET 003AB6C4  GET 003AB6D4  P1_String
SBUS2:I2S:TRIGger:PATTern:FORMat                     #0434  SET 003AB6A4  GET 003AB6B4  P0_008A3D10
SBUS2:I2S:TRIGger:RANGe                              #0429  SET 003AB444  GET 003AB4A0  P1_Int32
SBUS2:I2S:TWIDth                                     #0423  SET 003AB18C  GET 003AB1CC  P1_Int32
SBUS2:I2S:WSLow                                      #0426  SET 003AB300  GET 003AB340  P0_008A39D4
SBUS2:IIC:ASIZe                                      #0369  SET 003A9C38  GET 003A9C7C  P0_008A3768
SBUS2:IIC:SOURce:CLOCk                               #0373  SET 003A9DF0  GET 003A9E30  P0_008A439C
SBUS2:IIC:SOURce:DATA                                #0374  SET 003A9E6C  GET 003A9EAC  P0_008A439C
SBUS2:IIC:TRIGger:PATTern:ADDRess                    #0370  SET 003A9C88  GET 003A9CE4  P1_Int32
SBUS2:IIC:TRIGger:PATTern:DAT2                       #0372  SET 003A9D58  GET 003A9DB4  P1_Int32
SBUS2:IIC:TRIGger:PATTern:DATA                       #0371  SET 003A9CF0  GET 003A9D4C  P1_Int32
SBUS2:IIC:TRIGger:PATTern:DATA2                      #0372  SET 003A9D58  GET 003A9DB4  P1_Int32
SBUS2:IIC:TRIGger:QUALifier                          #0375  SET 003A9EE8  GET 003A9F28  P0_008A3BC0
SBUS2:IIC:TRIGger:TYPE                               #0376  SET 003A9F64  GET 003A9FA4  P0_008A35AC
SBUS2:LIN:PARity                                     #0377  SET 003A9FE4  GET 003AA028  P1_BoolNrf
SBUS2:LIN:SAMP                                       #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS2:LIN:SAMPLELOCATION                             #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS2:LIN:SAMPLEPOINT                                #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS2:LIN:SIGNal:BAUDrate                            #0384  SET 003AA254  GET 003AA29C  P1_Int32
SBUS2:LIN:SIGNal:DEFinition                          #0388  SET 003AA39C  GET 003AA3DC  P0_008A3660
SBUS2:LIN:SOURce                                     #0381  SET 003AA16C  GET 003AA1AC  P0_008A439C
SBUS2:LIN:STANdard                                   #0382  SET 003AA1E8  GET 003AA228  P0_008A36AC
SBUS2:LIN:SYNCbreak                                  #0383  SET 003AA234  GET 003AA244  P1_Int16
SBUS2:LIN:TRIGger                                    #0378  SET 003AA064  GET 003AA0A4  P0_008A3680
SBUS2:LIN:TRIGger:ID                                 #0379  SET 003AA0B0  GET 003AA110  P1_Int32
SBUS2:LIN:TRIGger:PATTern:DATA                       #0386  SET 003AA2C8  GET 003AA2D8  P1_String
SBUS2:LIN:TRIGger:PATTern:DATA:LENGth                #0387  SET 003AA31C  GET 003AA360  P0_008A1D90
SBUS2:LIN:TRIGger:PATTern:FORMat                     #0385  SET 003AA2A8  GET 003AA2B8  P0_008A3D10
SBUS2:M1553:AUTosetup                                #0437  SET 003AB79C
SBUS2:M1553:BASe                                     #0436  SET 003AB718  GET 003AB75C  P0_008A36F4
SBUS2:M1553:SOURce                                   #0438  SET 003AB7D8  GET 003AB81C  P0_008A439C
SBUS2:M1553:TRIGger:PATTern:DATA                     #0441  SET 003AB918  GET 003AB928  P1_String
SBUS2:M1553:TRIGger:RTA                              #0439  SET 003AB828  GET 003AB888  P1_Int32
SBUS2:M1553:TRIGger:TYPE                             #0440  SET 003AB8C8  GET 003AB90C  P0_008A3A28
SBUS2:MODE                                           #0336  SET 003A9328  GET 003A936C  P0_008A3718
SBUS2:SETup                                          #0334                GET 003A92C0
SBUS2:SPI:BITorder                                   #0391  SET 003AA51C  GET 003AA560  P0_008A3780
SBUS2:SPI:CLOCk:SLOPe                                #0396  SET 003AA78C  GET 003AA7CC  P0_008A4320
SBUS2:SPI:CLOCk:TIMeout                              #0397  SET 003AA808  GET 003AA848  P1_Float64
SBUS2:SPI:FRAMing                                    #0389  SET 003AA418  GET 003AA458  P0_008A36C4
SBUS2:SPI:SOURce:CLOCk                               #0392  SET 003AA59C  GET 003AA5DC  P0_008A439C
SBUS2:SPI:SOURce:DATA                                #0393  SET 003AA618  GET 003AA658  P0_008A439C
SBUS2:SPI:SOURce:FRAMe                               #0395  SET 003AA710  GET 003AA750  P0_008A439C
SBUS2:SPI:SOURce:MISO                                #0394  SET 003AA694  GET 003AA6D4  P0_008A439C
SBUS2:SPI:SOURce:MOSI                                #0393  SET 003AA618  GET 003AA658  P0_008A439C
SBUS2:SPI:TRIGger:PATTern:DATA                       #0398  SET 003AA854  GET 003AA864  P1_String
SBUS2:SPI:TRIGger:PATTern:MISO:DATA                  #0400  SET 003AA8F0  GET 003AA900  P1_String
SBUS2:SPI:TRIGger:PATTern:MISO:WIDTh                 #0401  SET 003AA940  GET 003AA980  P1_Int32
SBUS2:SPI:TRIGger:PATTern:MOSI:DATA                  #0398  SET 003AA854  GET 003AA864  P1_String
SBUS2:SPI:TRIGger:PATTern:MOSI:WIDTh                 #0399  SET 003AA8A4  GET 003AA8E4  P1_Int32
SBUS2:SPI:TRIGger:PATTern:WIDTh                      #0399  SET 003AA8A4  GET 003AA8E4  P1_Int32
SBUS2:SPI:TRIGger:TYPE                               #0402  SET 003AA9BC  GET 003AA9FC  P0_008A36E8
SBUS2:SPI:WIDTh                                      #0390  SET 003AA498  GET 003AA4DC  P1_Int32
SBUS2:UART:BASe                                      #0403  SET 003AAA3C  GET 003AAA80  P0_008A36F4
SBUS2:UART:BAUDrate                                  #0413  SET 003AAD00  GET 003AAD48  P1_Int32
SBUS2:UART:BITorder                                  #0415  SET 003AAE00  GET 003AAE40  P0_008A3780
SBUS2:UART:COUNt:ERRor                               #0406                GET 003AAAE0
SBUS2:UART:COUNt:RESet                               #0405  SET 003AAAD0
SBUS2:UART:COUNt:RXFRames                            #0408                GET 003AAB00
SBUS2:UART:COUNt:TXFRames                            #0407                GET 003AAAF0
SBUS2:UART:FRAMing                                   #0404  SET 003AAA8C  GET 003AAAB0  P0_008A38E8
SBUS2:UART:PARity                                    #0412  SET 003AACB4  GET 003AACF4  P0_008A38F4
SBUS2:UART:POLarity                                  #0414  SET 003AAD84  GET 003AADC4  P0_008A3914
SBUS2:UART:SOURce:RX                                 #0410  SET 003AABBC  GET 003AABFC  P0_008A37B0
SBUS2:UART:SOURce:TX                                 #0409  SET 003AAB40  GET 003AAB80  P0_008A37B0
SBUS2:UART:TRIGger:BASe                              #0418  SET 003AAF74  GET 003AAFB4  P0_008A4298
SBUS2:UART:TRIGger:BURSt                             #0421  SET 003AB0A4  GET 003AB0C8  P0_008A39A0
SBUS2:UART:TRIGger:DATA                              #0419  SET 003AAFC0  GET 003AB01C  P1_Int32
SBUS2:UART:TRIGger:IDLe                              #0420  SET 003AB058  GET 003AB098  P1_Float64
SBUS2:UART:TRIGger:QUALifier                         #0417  SET 003AAEF8  GET 003AAF38  P0_008A397C
SBUS2:UART:TRIGger:TYPE                              #0416  SET 003AAE7C  GET 003AAEBC  P0_008A3920
SBUS2:UART:WIDTh                                     #0411  SET 003AAC38  GET 003AAC78  P0_008A1D90
SBUS2:VIEW                                           #0335  SET 003A92D4  GET 003A92E4  P1_BoolNrf
SBUS:A429:AUTosetup                                  #0443  SET 003AB9F0
SBUS:A429:BASe                                       #0442  SET 003AB96C  GET 003AB9B0  P0_008A36F4
SBUS:A429:BAUDrate                                   #0447  SET 003ABB84  GET 003ABBCC  P1_Int32
SBUS:A429:COUNt:ERRor                                #0456                GET 003ABE3C
SBUS:A429:COUNt:RESet                                #0455  SET 003ABE2C
SBUS:A429:COUNt:WORD                                 #0457                GET 003ABE4C
SBUS:A429:FORMat                                     #0445  SET 003ABAB0  GET 003ABAF4  P0_008A3AC8
SBUS:A429:SIGNal                                     #0448  SET 003ABC0C  GET 003ABC50  P0_008A3B08
SBUS:A429:SOURce                                     #0444  SET 003ABA2C  GET 003ABA70  P0_008A439C
SBUS:A429:SPEed                                      #0446  SET 003ABB34  GET 003ABB78  P0_008A3AE8
SBUS:A429:TRIGger:LABel                              #0450  SET 003ABCE0  GET 003ABD40  P1_Int32
SBUS:A429:TRIGger:PATTern:DATA                       #0452  SET 003ABDBC  GET 003ABDCC  P1_String
SBUS:A429:TRIGger:PATTern:SDI                        #0453  SET 003ABDDC  GET 003ABDEC  P1_String
SBUS:A429:TRIGger:PATTern:SSM                        #0454  SET 003ABDFC  GET 003ABE0C  P1_String
SBUS:A429:TRIGger:RANGe                              #0451  SET 003ABD4C  GET 003ABDA8  P1_Int32
SBUS:A429:TRIGger:TYPE                               #0449  SET 003ABC90  GET 003ABCD4  P0_008A3A6C
SBUS:CAN:COUNt:ERRor                                 #0347                GET 003A96B0
SBUS:CAN:COUNt:OVERload                              #0348                GET 003A96C0
SBUS:CAN:COUNt:RESet                                 #0346  SET 003A96A8
SBUS:CAN:COUNt:TOTal                                 #0349                GET 003A96D0
SBUS:CAN:COUNt:UTILization                           #0350                GET 003A96E0
SBUS:CAN:SAMP                                        #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS:CAN:SAMPLEPOINT                                 #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS:CAN:SAMPlelocation                              #0342  SET 003A953C  GET 003A954C  P1_Float32
SBUS:CAN:SIGNal:BAUDrate                             #0343  SET 003A955C  GET 003A95A4  P1_Int32
SBUS:CAN:SIGNal:DEFinition                           #0344  SET 003A95E0  GET 003A9620  P0_008A3480
SBUS:CAN:SOURce                                      #0345  SET 003A965C  GET 003A969C  P0_008A439C
SBUS:CAN:TRIGger                                     #0337  SET 003A93A8  GET 003A93E8  P0_008A34B8
SBUS:CAN:TRIGger:PATTern:DATA                        #0338  SET 003A93F4  GET 003A9404  P1_String
SBUS:CAN:TRIGger:PATTern:DATA:LENGth                 #0339  SET 003A9448  GET 003A948C  P0_008A1D90
SBUS:CAN:TRIGger:PATTern:ID                          #0340  SET 003A9498  GET 003A94A8  P1_String
SBUS:CAN:TRIGger:PATTern:ID:MODE                     #0341  SET 003A94EC  GET 003A9530  P0_008A3B70
SBUS:DISPlay                                         #0335  SET 003A92D4  GET 003A92E4  P1_BoolNrf
SBUS:FLEXray:AUTosetup                               #0355  SET 003A98C8
SBUS:FLEXray:BAUDrate                                #0353  SET 003A97F0  GET 003A9800  P1_Int32
SBUS:FLEXray:CHANnel                                 #0354  SET 003A9844  GET 003A9888  P0_008A3798
SBUS:FLEXray:COUNt:ERRor                             #0357                GET 003A98F0
SBUS:FLEXray:COUNt:NULL                              #0358                GET 003A98FC
SBUS:FLEXray:COUNt:RESet                             #0356  SET 003A98E0
SBUS:FLEXray:COUNt:SYNC                              #0360                GET 003A991C
SBUS:FLEXray:COUNt:TOTal                             #0359                GET 003A990C
SBUS:FLEXray:SOURce                                  #0352  SET 003A97A0  GET 003A97E4  P0_008A4DAC
SBUS:FLEXray:TRIGger                                 #0351  SET 003A9720  GET 003A9760  P0_008A34FC
SBUS:FLEXray:TRIGger:ERRor:TYPE                      #0368  SET 003A9BB8  GET 003A9BF8  P0_008A358C
SBUS:FLEXray:TRIGger:EVENt:AUToset                   #0361  SET 003A9960
SBUS:FLEXray:TRIGger:EVENt:BSS:ID                    #0363  SET 003A99EC  GET 003A9A10  P0_008A3F44
SBUS:FLEXray:TRIGger:EVENt:TYPE                      #0362  SET 003A999C  GET 003A99E0  P0_008A351C
SBUS:FLEXray:TRIGger:FRAMe:CCBase                    #0364  SET 003A9A54  GET 003A9A98  P0_008A1D90
SBUS:FLEXray:TRIGger:FRAMe:CCRepetition              #0365  SET 003A9AA4  GET 003A9AC8  P0_008A3F44
SBUS:FLEXray:TRIGger:FRAMe:ID                        #0367  SET 003A9B54  GET 003A9B78  P0_008A3F44
SBUS:FLEXray:TRIGger:FRAMe:TYPE                      #0366  SET 003A9B08  GET 003A9B48  P0_008A3548
SBUS:I2S:ALIGnment                                   #0425  SET 003AB284  GET 003AB2C4  P0_008A39B4
SBUS:I2S:BASe                                        #0422  SET 003AB10C  GET 003AB150  P0_008A36F4
SBUS:I2S:CLOCk:SLOPe                                 #0433  SET 003AB658  GET 003AB698  P0_008A4320
SBUS:I2S:RWIDth                                      #0424  SET 003AB208  GET 003AB248  P1_Int32
SBUS:I2S:SOURce:CLOCk                                #0430  SET 003AB4E4  GET 003AB524  P0_008A439C
SBUS:I2S:SOURce:DATA                                 #0432  SET 003AB5DC  GET 003AB61C  P0_008A439C
SBUS:I2S:SOURce:WSELect                              #0431  SET 003AB560  GET 003AB5A0  P0_008A439C
SBUS:I2S:TRIGger                                     #0428  SET 003AB3F8  GET 003AB438  P0_008A39EC
SBUS:I2S:TRIGger:AUDio                               #0427  SET 003AB37C  GET 003AB3BC  P0_008A3BE4
SBUS:I2S:TRIGger:PATTern:DATA                        #0435  SET 003AB6C4  GET 003AB6D4  P1_String
SBUS:I2S:TRIGger:PATTern:FORMat                      #0434  SET 003AB6A4  GET 003AB6B4  P0_008A3D10
SBUS:I2S:TRIGger:RANGe                               #0429  SET 003AB444  GET 003AB4A0  P1_Int32
SBUS:I2S:TWIDth                                      #0423  SET 003AB18C  GET 003AB1CC  P1_Int32
SBUS:I2S:WSLow                                       #0426  SET 003AB300  GET 003AB340  P0_008A39D4
SBUS:IIC:ASIZe                                       #0369  SET 003A9C38  GET 003A9C7C  P0_008A3768
SBUS:IIC:SOURce:CLOCk                                #0373  SET 003A9DF0  GET 003A9E30  P0_008A439C
SBUS:IIC:SOURce:DATA                                 #0374  SET 003A9E6C  GET 003A9EAC  P0_008A439C
SBUS:IIC:TRIGger:PATTern:ADDRess                     #0370  SET 003A9C88  GET 003A9CE4  P1_Int32
SBUS:IIC:TRIGger:PATTern:DAT2                        #0372  SET 003A9D58  GET 003A9DB4  P1_Int32
SBUS:IIC:TRIGger:PATTern:DATA                        #0371  SET 003A9CF0  GET 003A9D4C  P1_Int32
SBUS:IIC:TRIGger:PATTern:DATA2                       #0372  SET 003A9D58  GET 003A9DB4  P1_Int32
SBUS:IIC:TRIGger:QUALifier                           #0375  SET 003A9EE8  GET 003A9F28  P0_008A3BC0
SBUS:IIC:TRIGger:TYPE                                #0376  SET 003A9F64  GET 003A9FA4  P0_008A35AC
SBUS:LIN:PARity                                      #0377  SET 003A9FE4  GET 003AA028  P1_BoolNrf
SBUS:LIN:SAMP                                        #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS:LIN:SAMPLELOCATION                              #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS:LIN:SAMPLEPOINT                                 #0380  SET 003AA11C  GET 003AA12C  P1_Float32
SBUS:LIN:SIGNal:BAUDrate                             #0384  SET 003AA254  GET 003AA29C  P1_Int32
SBUS:LIN:SIGNal:DEFinition                           #0388  SET 003AA39C  GET 003AA3DC  P0_008A3660
SBUS:LIN:SOURce                                      #0381  SET 003AA16C  GET 003AA1AC  P0_008A439C
SBUS:LIN:STANdard                                    #0382  SET 003AA1E8  GET 003AA228  P0_008A36AC
SBUS:LIN:SYNCbreak                                   #0383  SET 003AA234  GET 003AA244  P1_Int16
SBUS:LIN:TRIGger                                     #0378  SET 003AA064  GET 003AA0A4  P0_008A3680
SBUS:LIN:TRIGger:ID                                  #0379  SET 003AA0B0  GET 003AA110  P1_Int32
SBUS:LIN:TRIGger:PATTern:DATA                        #0386  SET 003AA2C8  GET 003AA2D8  P1_String
SBUS:LIN:TRIGger:PATTern:DATA:LENGth                 #0387  SET 003AA31C  GET 003AA360  P0_008A1D90
SBUS:LIN:TRIGger:PATTern:FORMat                      #0385  SET 003AA2A8  GET 003AA2B8  P0_008A3D10
SBUS:M1553:AUTosetup                                 #0437  SET 003AB79C
SBUS:M1553:BASe                                      #0436  SET 003AB718  GET 003AB75C  P0_008A36F4
SBUS:M1553:SOURce                                    #0438  SET 003AB7D8  GET 003AB81C  P0_008A439C
SBUS:M1553:TRIGger:PATTern:DATA                      #0441  SET 003AB918  GET 003AB928  P1_String
SBUS:M1553:TRIGger:RTA                               #0439  SET 003AB828  GET 003AB888  P1_Int32
SBUS:M1553:TRIGger:TYPE                              #0440  SET 003AB8C8  GET 003AB90C  P0_008A3A28
SBUS:MODE                                            #0336  SET 003A9328  GET 003A936C  P0_008A3718
SBUS:SETup                                           #0334                GET 003A92C0
SBUS:SPI:BITorder                                    #0391  SET 003AA51C  GET 003AA560  P0_008A3780
SBUS:SPI:CLOCk:SLOPe                                 #0396  SET 003AA78C  GET 003AA7CC  P0_008A4320
SBUS:SPI:CLOCk:TIMeout                               #0397  SET 003AA808  GET 003AA848  P1_Float64
SBUS:SPI:FRAMing                                     #0389  SET 003AA418  GET 003AA458  P0_008A36C4
SBUS:SPI:SOURce:CLOCk                                #0392  SET 003AA59C  GET 003AA5DC  P0_008A439C
SBUS:SPI:SOURce:DATA                                 #0393  SET 003AA618  GET 003AA658  P0_008A439C
SBUS:SPI:SOURce:FRAMe                                #0395  SET 003AA710  GET 003AA750  P0_008A439C
SBUS:SPI:SOURce:MISO                                 #0394  SET 003AA694  GET 003AA6D4  P0_008A439C
SBUS:SPI:SOURce:MOSI                                 #0393  SET 003AA618  GET 003AA658  P0_008A439C
SBUS:SPI:TRIGger:PATTern:DATA                        #0398  SET 003AA854  GET 003AA864  P1_String
SBUS:SPI:TRIGger:PATTern:MISO:DATA                   #0400  SET 003AA8F0  GET 003AA900  P1_String
SBUS:SPI:TRIGger:PATTern:MISO:WIDTh                  #0401  SET 003AA940  GET 003AA980  P1_Int32
SBUS:SPI:TRIGger:PATTern:MOSI:DATA                   #0398  SET 003AA854  GET 003AA864  P1_String
SBUS:SPI:TRIGger:PATTern:MOSI:WIDTh                  #0399  SET 003AA8A4  GET 003AA8E4  P1_Int32
SBUS:SPI:TRIGger:PATTern:WIDTh                       #0399  SET 003AA8A4  GET 003AA8E4  P1_Int32
SBUS:SPI:TRIGger:TYPE                                #0402  SET 003AA9BC  GET 003AA9FC  P0_008A36E8
SBUS:SPI:WIDTh                                       #0390  SET 003AA498  GET 003AA4DC  P1_Int32
SBUS:UART:BASe                                       #0403  SET 003AAA3C  GET 003AAA80  P0_008A36F4
SBUS:UART:BAUDrate                                   #0413  SET 003AAD00  GET 003AAD48  P1_Int32
SBUS:UART:BITorder                                   #0415  SET 003AAE00  GET 003AAE40  P0_008A3780
SBUS:UART:COUNt:ERRor                                #0406                GET 003AAAE0
SBUS:UART:COUNt:RESet                                #0405  SET 003AAAD0
SBUS:UART:COUNt:RXFRames                             #0408                GET 003AAB00
SBUS:UART:COUNt:TXFRames                             #0407                GET 003AAAF0
SBUS:UART:FRAMing                                    #0404  SET 003AAA8C  GET 003AAAB0  P0_008A38E8
SBUS:UART:PARity                                     #0412  SET 003AACB4  GET 003AACF4  P0_008A38F4
SBUS:UART:POLarity                                   #0414  SET 003AAD84  GET 003AADC4  P0_008A3914
SBUS:UART:SOURce:RX                                  #0410  SET 003AABBC  GET 003AABFC  P0_008A37B0
SBUS:UART:SOURce:TX                                  #0409  SET 003AAB40  GET 003AAB80  P0_008A37B0
SBUS:UART:TRIGger:BASe                               #0418  SET 003AAF74  GET 003AAFB4  P0_008A4298
SBUS:UART:TRIGger:BURSt                              #0421  SET 003AB0A4  GET 003AB0C8  P0_008A39A0
SBUS:UART:TRIGger:DATA                               #0419  SET 003AAFC0  GET 003AB01C  P1_Int32
SBUS:UART:TRIGger:IDLe                               #0420  SET 003AB058  GET 003AB098  P1_Float64
SBUS:UART:TRIGger:QUALifier                          #0417  SET 003AAEF8  GET 003AAF38  P0_008A397C
SBUS:UART:TRIGger:TYPE                               #0416  SET 003AAE7C  GET 003AAEBC  P0_008A3920
SBUS:UART:WIDTh                                      #0411  SET 003AAC38  GET 003AAC78  P0_008A1D90
SBUS:VIEW                                            #0335  SET 003A92D4  GET 003A92E4  P1_BoolNrf
SEARch:COUNt                                         #0461                GET 003ABF04
SEARch:EDGE:SLOPe                                    #0501  SET 003AC818  GET 003AC83C  P0_008A4344
SEARch:EDGE:SOURce                                   #0502  SET 003AC860  GET 003AC884  P0_008A439C
SEARch:EVENt                                         #0460  SET 003ABEEC  GET 003ABEF8  P0_008A1D90
SEARch:GLITch:GREaterthan                            #0503  SET 003AC8A8  GET 003AC8CC  P1_Float64
SEARch:GLITch:LESSthan                               #0504  SET 003AC8F0  GET 003AC914  P1_Float64
SEARch:GLITch:POLarity                               #0507  SET 003AC9A4  GET 003AC9C8  P0_008A4320
SEARch:GLITch:QUALifier                              #0505  SET 003AC938  GET 003AC95C  P0_008A3FF4
SEARch:GLITch:RANGe                                  #0506  SET 003AC970  GET 003AC984  P1_Float64
SEARch:GLITch:SOURce                                 #0508  SET 003AC9EC  GET 003ACA10  P0_008A439C
SEARch:MODE                                          #0459  SET 003ABEB4  GET 003ABED8  P0_008A3B28
SEARch:RUNT:POLarity                                 #0509  SET 003ACA34  GET 003ACA58  P0_008A4344
SEARch:RUNT:QUALifier                                #0510  SET 003ACA7C  GET 003ACAA0  P0_008A3FF4
SEARch:RUNT:SOURce                                   #0512  SET 003ACB0C  GET 003ACB30  P0_008A439C
SEARch:RUNT:TIME                                     #0511  SET 003ACAC4  GET 003ACAE8  P1_Float64
SEARch:SERial:A429:LABel                             #0497  SET 003AC758  GET 003AC7B4  P1_Int32
SEARch:SERial:A429:MODE                              #0496  SET 003AC708  GET 003AC74C  P0_008A3D98
SEARch:SERial:A429:PATTern:DATA                      #0498  SET 003AC7C0  GET 003AC7CC  P1_String
SEARch:SERial:A429:PATTern:SDI                       #0499  SET 003AC7D8  GET 003AC7E4  P1_String
SEARch:SERial:A429:PATTern:SSM                       #0500  SET 003AC7F0  GET 003AC7FC  P1_String
SEARch:SERial:CAN:MODE                               #0466  SET 003ABFE0  GET 003AC004  P0_008A3B88
SEARch:SERial:CAN:PATTern:DATA                       #0462  SET 003ABF10  GET 003ABF1C  P1_String
SEARch:SERial:CAN:PATTern:DATA:LENGth                #0463  SET 003ABF38  GET 003ABF5C  P0_008A1D90
SEARch:SERial:CAN:PATTern:ID                         #0464  SET 003ABF70  GET 003ABF7C  P1_String
SEARch:SERial:CAN:PATTern:ID:MODE                    #0465  SET 003ABF98  GET 003ABFBC  P0_008A3B70
SEARch:SERial:FLEXray:CYCLe                          #0493  SET 003AC648  GET 003AC668  P0_008A3F44
SEARch:SERial:FLEXray:DATA                           #0494  SET 003AC674  GET 003AC680  P1_String
SEARch:SERial:FLEXray:DATA:LENGth                    #0495  SET 003AC69C  GET 003AC6C0  P0_008A1D90
SEARch:SERial:FLEXray:FRAMe                          #0492  SET 003AC61C  GET 003AC63C  P0_008A3F44
SEARch:SERial:FLEXray:MODE                           #0491  SET 003AC5E4  GET 003AC608  P0_008A3D68
SEARch:SERial:I2S:AUDio                              #0472  SET 003AC190  GET 003AC1B4  P0_008A3BE4
SEARch:SERial:I2S:MODE                               #0473  SET 003AC1D8  GET 003AC1FC  P0_008A3C98
SEARch:SERial:I2S:PATTern:DATA                       #0476  SET 003AC28C  GET 003AC298  P1_String
SEARch:SERial:I2S:PATTern:FORMat                     #0475  SET 003AC274  GET 003AC280  P0_008A3D10
SEARch:SERial:I2S:RANGe                              #0474  SET 003AC210  GET 003AC264  P1_Int32
SEARch:SERial:IIC:MODE                               #0471  SET 003AC148  GET 003AC16C  P0_008A3C3C
SEARch:SERial:IIC:PATTern:ADDRess                    #0467  SET 003AC018  GET 003AC04C  P1_Int32
SEARch:SERial:IIC:PATTern:DAT2                       #0469  SET 003AC0A8  GET 003AC0DC  P1_Int32
SEARch:SERial:IIC:PATTern:DATA                       #0468  SET 003AC060  GET 003AC094  P1_Int32
SEARch:SERial:IIC:PATTern:DATA2                      #0469  SET 003AC0A8  GET 003AC0DC  P1_Int32
SEARch:SERial:IIC:QUALifier                          #0470  SET 003AC100  GET 003AC124  P0_008A3BC0
SEARch:SERial:LIN:ID                                 #0478  SET 003AC2EC  GET 003AC320  P1_Int32
SEARch:SERial:LIN:MODE                               #0477  SET 003AC2B4  GET 003AC2D8  P0_008A3C04
SEARch:SERial:LIN:PATTern:DATA                       #0480  SET 003AC34C  GET 003AC358  P1_String
SEARch:SERial:LIN:PATTern:DATA:LENGth                #0481  SET 003AC374  GET 003AC398  P0_008A1D90
SEARch:SERial:LIN:PATTern:FORMat                     #0479  SET 003AC334  GET 003AC340  P0_008A3D10
SEARch:SERial:M1553:MODE                             #0488  SET 003AC53C  GET 003AC560  P0_008A3D30
SEARch:SERial:M1553:PATTern:DATA                     #0490  SET 003AC5BC  GET 003AC5C8  P1_String
SEARch:SERial:M1553:RTA                              #0489  SET 003AC574  GET 003AC5A8  P1_Int32
SEARch:SERial:SPI:MODE                               #0482  SET 003AC3BC  GET 003AC3E0  P0_008A3C24
SEARch:SERial:SPI:PATTern:DATA                       #0483  SET 003AC3F4  GET 003AC400  P1_String
SEARch:SERial:SPI:PATTern:WIDTh                      #0484  SET 003AC41C  GET 003AC440  P1_Int32
SEARch:SERial:UART:DATA                              #0487  SET 003AC4E4  GET 003AC518  P1_Int32
SEARch:SERial:UART:MODE                              #0485  SET 003AC464  GET 003AC488  P0_008A3CC8
SEARch:SERial:UART:QUALifier                         #0486  SET 003AC4AC  GET 003AC4D0  P0_008A3BC0
SEARch:STATe                                         #0458  SET 003ABE6C  GET 003ABE90  P1_BoolNrf
SEARch:TRANsition:QUALifier                          #0514  SET 003ACB9C  GET 003ACBC0  P0_008A3FF4
SEARch:TRANsition:SLOPe                              #0513  SET 003ACB54  GET 003ACB78  P0_008A4320
SEARch:TRANsition:SOURce                             #0516  SET 003ACC2C  GET 003ACC50  P0_008A439C
SEARch:TRANsition:TIME                               #0515  SET 003ACBE4  GET 003ACC08  P1_Float64
SELect                                               #0819                GET 003AFBCC
SELect:CH1:DISPlay                                   #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:CH2:DISPlay                                   #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:CH3:DISPlay                                   #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:CH4:DISPlay                                   #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:MATH1:DISPlay                                 #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:MATH:DISPlay                                  #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:REF1:DISPlay                                  #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:REF2:DISPlay                                  #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:REF3:DISPlay                                  #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SELect:REF4:DISPlay                                  #0820  SET 003AFBD8  GET 003AFBE8  P1_BoolNrf
SERial                                               #0299  SET 003A8CA4  GET 003A8CC8  P0_008A300C
SINGle                                               #0295  SET 003A8C5C                             <2>
SRE                                                  #0010  SET 003A423C  GET 003A424C  P1_Int32
STATus                                               #0300                GET 003A8CEC
STB                                                  #0011                GET 003A425C
STOP                                                 #0295  SET 003A8C5C                             <1>
SYSTem:COMMunicate:GPIB:SELF:ADDRess                 #0520  SET 003ACCB0  GET 003ACCD4  P0_008A1D90
SYSTem:COMMunicate:LAN:CONTrol                       #0521                GET 003ACCE8
SYSTem:COMMunicate:TCPip:CONTrol                     #0521                GET 003ACCE8
SYSTem:DATA:VALue                                    #0549                GET 003AD194
SYSTem:DATA:VERify                                   #0548                GET 003AD180
SYSTem:DATE                                          #0523  SET 003ACD40  GET 003ACD88  P1_Int16
SYSTem:DEBug                                         #0524  SET 003ACD9C                P1_BoolNrf
SYSTem:DEBug:CLEar                                   #0531  SET 003ACF50
SYSTem:DEBug:DATA                                    #0532                GET 003ACF60
SYSTem:DEBug:DESTination                             #0525  SET 003ACE00  GET 003ACE24  P0_008A3F24
SYSTem:DEBug:DISPlay                                 #0530  SET 003ACF08  GET 003ACF2C  P1_BoolNrf
SYSTem:DEBug:FNAMe                                   #0526  SET 003ACE38  GET 003ACE44  P1_String
SYSTem:DEBug:STATe                                   #0528  SET 003ACE98  GET 003ACEA4  P1_BoolNrf
SYSTem:DEBug:TRANsparent                             #0529  SET 003ACEC0  GET 003ACEE4  P1_BoolNrf
SYSTem:DEBug:WMODe                                   #0527  SET 003ACE60  GET 003ACE84  P0_008A3F0C
SYSTem:DIDentifier                                   #0550                GET 003AD1A8
SYSTem:DSP                                           #0533  SET 003ACF64                P1_String
SYSTem:ERRor                                         #0517                GET 003ACC64
SYSTem:ERRor                                         #0517                GET 003ACC64
SYSTem:HID                                           #0550                GET 003AD1A8
SYSTem:INTernal:ASSert                               #0586  SET 003AD4A0
SYSTem:INTernal:CRASh                                #0587  SET 003AD4A4
SYSTem:INTernal:FWD                                  #0611  SET 003AD6BC                P1_BoolNrf
SYSTem:INTernal:INSTall                              #0589  SET 003AD4AC                P1_String
SYSTem:INTernal:INSTall                              #0764  SET 003AD4AC                P1_String
SYSTem:INTernal:LAN:ADDRess:DNS                      #0598  SET 003AD570  GET 003AD57C  P1_String
SYSTem:INTernal:LAN:ADDRess:DNS2                     #0599  SET 003AD588  GET 003AD594  P1_String
SYSTem:INTernal:LAN:ADDRess:DNS3                     #0600  SET 003AD5A0  GET 003AD5AC  P1_String
SYSTem:INTernal:LAN:ADDRess:GATeway                  #0597  SET 003AD558  GET 003AD564  P1_String
SYSTem:INTernal:LAN:ADDRess:IP                       #0595  SET 003AD528  GET 003AD534  P1_String
SYSTem:INTernal:LAN:ADDRess:SUBNet                   #0596  SET 003AD540  GET 003AD54C  P1_String
SYSTem:INTernal:LAN:APPLy                            #0593  SET 003AD4DC
SYSTem:INTernal:LAN:AUTomatic                        #0594  SET 003AD4F0  GET 003AD514  P1_BoolNrf
SYSTem:INTernal:LAN:CONFiguration                    #0603                GET 003AD5DC
SYSTem:INTernal:LAN:NAMe:DOMain                      #0602                GET 003AD5D0
SYSTem:INTernal:LAN:NAMe:HOST                        #0601  SET 003AD5B8  GET 003AD5C4  P1_String
SYSTem:INTernal:MTOTal                               #0591                GET 003AD4C4
SYSTem:INTernal:MUSage                               #0590                GET 003AD4B8
SYSTem:INTernal:REBoot                               #0588  SET 003AD4A8
SYSTem:INTernal:RTC                                  #0551  SET 003AD1B4  GET 003AD1C8  P0_008A1D90
SYSTem:INTernal:RTC:FT                               #0552  SET 003AD1DC  GET 003AD1E8  P1_BoolNrf
SYSTem:INTernal:TSERial                              #0592                GET 003AD4D0
SYSTem:LANGuage                                      #0536  SET 003ACF8C  GET 003ACF98  P0_008A5248
SYSTem:LANGuage                                      #0536  SET 003ACF8C  GET 003ACF98  P0_008A5248
SYSTem:LANGuage:DEFault                              #0537  SET 003ACFB4  GET 003ACFD8  P0_008A5248
SYSTem:LANGuage:DEFault                              #0537  SET 003ACFB4  GET 003ACFD8  P0_008A5248
SYSTem:LLED                                          #0538  SET 003ACFFC  GET 003AD020  P0_008A3E24
SYSTem:LOCK                                          #0539  SET 003AD034  GET 003AD040  P1_BoolNrf
SYSTem:MENU                                          #0560  SET 003AD270                P0_008A3E4C
SYSTem:NETWork:LOG:STARt                             #0605  SET 003AD630
SYSTem:NETWork:LOG:STOP                              #0606  SET 003AD634
SYSTem:PERSona:MANufacturer                          #0534  SET 003ACF70  GET 003ACF7C  P1_String
SYSTem:PERSona:MANufacturer:DEFault                  #0535  SET 003ACF88
SYSTem:PRECision                                     #0522  SET 003ACD08  GET 003ACD2C  P1_BoolNrf
SYSTem:PRESet                                        #0519  SET 003ACC9C
SYSTem:PRODuction:CADC                               #0558                GET 003AD234
SYSTem:PRODuction:CALibration:FACTory                #0581  SET 003AD438
SYSTem:PRODuction:CALibration:FACTory:STATus         #0582  SET 003AD448  GET 003AD464  P0_008A3ED4
SYSTem:PRODuction:CALibration:LOG                    #0579                GET 003AD40C
SYSTem:PRODuction:CALibration:MODe                   #0580  SET 003AD410  GET 003AD41C  P0_008A3EB4
SYSTem:PRODuction:CALibration:RST                    #0578  SET 003AD408
SYSTem:PRODuction:CALibration:SIGGain                #0583  SET 003AD474                P0_008A1D90
SYSTem:PRODuction:CDF                                #0571                GET 003AD36C
SYSTem:PRODuction:DOWNload                           #0569                GET 003AD354
SYSTem:PRODuction:GPIO                               #0559  SET 003AD248  GET 003AD25C  P0_008A1D90
SYSTem:PRODuction:INIT:STATus                        #0585                GET 003AD494
SYSTem:PRODuction:KEY                                #0573  SET 003AD384                P0_008A3E3C
SYSTem:PRODuction:KEY:MAXimum                        #0574                GET 003AD3A0
SYSTem:PRODuction:KNOB                               #0575  SET 003AD3AC                P0_008A3E3C
SYSTem:PRODuction:KNOB:MAXimum                       #0576                GET 003AD3E4
SYSTem:PRODuction:LAN:MACaddress                     #0562  SET 003AD294  GET 003AD2DC  P1_UInt8
SYSTem:PRODuction:LAN:RESet                          #0563  SET 003AD318
SYSTem:PRODuction:LICense:ID                         #0566                GET 003AD338
SYSTem:PRODuction:LICense:INSTall                    #0567  SET 003AD344                P1_FileDef
SYSTem:PRODuction:LUG                                #0564  SET 003AD31C  GET 003AD328  P0_008A3E7C
SYSTem:PRODuction:MLOCkout                           #0577  SET 003AD3F0  GET 003AD3FC  P1_BoolNrf
SYSTem:PRODuction:MNUMber                            #0555                GET 003AD218
SYSTem:PRODuction:NAND:MTD                           #0584                GET 003AD480
SYSTem:PRODuction:RPRocess                           #0570  SET 003AD360                P1_String
SYSTem:PRODuction:SEAL                               #0554  SET 003AD208  GET 003AD20C
SYSTem:PRODuction:SERase                             #0565  SET 003AD334
SYSTem:PRODuction:SNUMber                            #0556                GET 003AD224
SYSTem:PRODuction:SSCRipt                            #0561  SET 003AD27C  GET 003AD288  P1_String
SYSTem:PRODuction:SSTorage:CLEar                     #0557  SET 003AD230
SYSTem:PRODuction:TFRequency                         #0553                GET 003AD1F4
SYSTem:PRODuction:UPLoad                             #0568  SET 003AD348                P1_String
SYSTem:PRODuction:USB:HOST                           #0572                GET 003AD378
SYSTem:PROTection:LOCK                               #0542  SET 003AD0A4  GET 003AD0C8  P1_BoolNrf
SYSTem:RFP:ACTion                                    #0608  SET 003AD680                P0_008A1D90
SYSTem:RFP:DISPlay                                   #0610                GET 003AD6A8
SYSTem:RFP:LED                                       #0609                GET 003AD69C
SYSTem:RLOGger                                       #0524  SET 003ACD9C                P1_BoolNrf
SYSTem:RLOGger:CLEar                                 #0531  SET 003ACF50
SYSTem:RLOGger:DATA                                  #0532                GET 003ACF60
SYSTem:RLOGger:DESTination                           #0525  SET 003ACE00  GET 003ACE24  P0_008A3F24
SYSTem:RLOGger:DISPlay                               #0530  SET 003ACF08  GET 003ACF2C  P1_BoolNrf
SYSTem:RLOGger:FNAMe                                 #0526  SET 003ACE38  GET 003ACE44  P1_String
SYSTem:RLOGger:STATe                                 #0528  SET 003ACE98  GET 003ACEA4  P1_BoolNrf
SYSTem:RLOGger:TRANsparent                           #0529  SET 003ACEC0  GET 003ACEE4  P1_BoolNrf
SYSTem:RLOGger:WMODe                                 #0527  SET 003ACE60  GET 003ACE84  P0_008A3F0C
SYSTem:SETup                                         #0518  SET 003ACC78  GET 003ACC8C  P1_SysSDef
SYSTem:SIDNstring                                    #0544  SET 003AD0F4  GET 003AD100  P1_String
SYSTem:SIDNstring                                    #0544  SET 003AD0F4  GET 003AD100  P1_String
SYSTem:SPATh                                         #0543  SET 003AD0DC  GET 003AD0E8  P1_String
SYSTem:SPLash                                        #0604  SET 003AD5F8  GET 003AD61C  P0_008A3F58
SYSTem:TIME                                          #0540  SET 003AD04C  GET 003AD068  P1_Int16
SYSTem:TZONe                                         #0541  SET 003AD07C  GET 003AD088  P1_Int16
SYSTem:USB:EJECt                                     #0547  SET 003AD160                P0_008A3F44
SYSTem:USB:PLISt                                     #0546                GET 003AD154
TEMPerature                                          #0301                GET 003A8D00
TER                                                  #0296                GET 003A8C64
TEST:DSTart                                          #0067  SET 003A4D10
TEST:RESult                                          #0066                GET 003A4D0C
TEST:STARt                                           #0064  SET 003A4CF8
TEST:STATus                                          #0065                GET 003A4CFC
TIMebase                                             #0612                GET 003AD6C8
TIMebase:MAIN:DELay                                  #0617  SET 003AD798  GET 003AD7BC  P1_Float64
TIMebase:MAIN:POSition                               #0617  SET 003AD798  GET 003AD7BC  P1_Float64
TIMebase:MAIN:RANGe                                  #0616  SET 003AD754  GET 003AD774  P1_Float64
TIMebase:MAIN:SCALe                                  #0618  SET 003AD7E0  GET 003AD804  P1_Float64
TIMebase:MODE                                        #0613  SET 003AD6DC  GET 003AD6E8  P0_008A3F8C
TIMebase:REF                                         #0614  SET 003AD704  GET 003AD728  P0_008A3F6C
TIMebase:REFClock                                    #0615  SET 003AD73C  GET 003AD748  P1_BoolNrf
TIMebase:REFERENCE                                   #0614  SET 003AD704  GET 003AD728  P0_008A3F6C
TIMebase:SETup                                       #0612                GET 003AD6C8
TIMebase:VERNier                                     #0622  SET 003AD8EC  GET 003AD910  P1_BoolNrf
TIMebase:WINDow:DELay                                #0620  SET 003AD85C  GET 003AD880  P1_Float64
TIMebase:WINDow:POSition                             #0620  SET 003AD85C  GET 003AD880  P1_Float64
TIMebase:WINDow:RANGe                                #0619  SET 003AD818  GET 003AD838  P1_Float64
TIMebase:WINDow:SCALe                                #0621  SET 003AD8A4  GET 003AD8C8  P1_Float64
TRG                                                  #0012  SET 003A427C
TRIGger                                              #0674                GET 003AEA2C
TRIGger:A                                            #0765                GET 003AF69C
TRIGger:A:EDGe                                       #0800                GET 003AFA04
TRIGger:A:EDGe:COUPling                              #0801  SET 003AFA10  GET 003AFA1C  P0_008A5268
TRIGger:A:EDGe:SLOpe                                 #0802  SET 003AFA28  GET 003AFA34  P0_008A5294
TRIGger:A:EDGe:SOUrce                                #0803  SET 003AFA40  GET 003AFA4C  P0_008A52B4
TRIGger:A:HOL                                        #0807                GET 003AFAB4
TRIGger:A:HOL:TIMe                                   #0808  SET 003AFAC0  GET 003AFAB4  P0_008A1D90
TRIGger:A:HOLDO:VALue                                #0809  SET 003AFAC0  GET 003AFAB4  P0_008A1D90
TRIGger:A:HOLDOFF                                    #0807                GET 003AFAB4
TRIGger:A:HOLDOFF:TIMe                               #0808  SET 003AFAC0  GET 003AFAB4  P0_008A1D90
TRIGger:A:LEVel                                      #0804  SET 003AFA58  GET 003AFA78  P0_008A52FC
TRIGger:A:LOGIc:CLAss                                #0796  SET 003AF9A4  GET 003AF9B0  P0_008A54F0
TRIGger:A:LOGIc:INPUT1:LOGICLevel                    #0794  SET 003AF96C  GET 003AF97C  P0_008A5508
TRIGger:A:LOGIc:INPUT1:SLOpe                         #0792  SET 003AF8FC  GET 003AF90C  P0_008A5294
TRIGger:A:LOGIc:INPUT1:SOUrce                        #0791  SET 003AF8DC  GET 003AF8EC  P0_008A4FC8
TRIGger:A:LOGIc:INPUT1:THReshold                     #0793  SET 003AF91C  GET 003AF95C  P0_008A539C
TRIGger:A:LOGIc:INPUT2:LOGICLevel                    #0794  SET 003AF96C  GET 003AF97C  P0_008A5508
TRIGger:A:LOGIc:INPUT2:SLOpe                         #0792  SET 003AF8FC  GET 003AF90C  P0_008A5294
TRIGger:A:LOGIc:INPUT2:SOUrce                        #0791  SET 003AF8DC  GET 003AF8EC  P0_008A4FC8
TRIGger:A:LOGIc:INPUT2:THReshold                     #0793  SET 003AF91C  GET 003AF95C  P0_008A539C
TRIGger:A:LOGIc:PATtern:DELTATime                    #0795  SET 003AF98C  GET 003AF998  P0_008A1D90
TRIGger:A:LOGIc:PATtern:FUNCtion                     #0798  SET 003AF9D4  GET 003AF9E0  P0_008A54C4
TRIGger:A:LOGIc:PATtern:WHEn                         #0797  SET 003AF9BC  GET 003AF9C8  P0_008A53B4
TRIGger:A:LOGIc:STATE:WHEn                           #0799  SET 003AF9EC  GET 003AF9F8  P0_008A53B4
TRIGger:A:MODe                                       #0805  SET 003AFA84  GET 003AFA90  P0_008A5314
TRIGger:A:PULse:CLAss                                #0766  SET 003AF6A8  GET 003AF6B4  P0_008A535C
TRIGger:A:PULse:RUNT:POLarity                        #0775  SET 003AF774  GET 003AF780  P0_008A537C
TRIGger:A:PULse:RUNT:THReshold                       #0776                GET 003AF78C
TRIGger:A:PULse:RUNT:THReshold:BOTh                  #0777  SET 003AF798                P0_008A539C
TRIGger:A:PULse:RUNT:THReshold:HIGH                  #0778  SET 003AF7A4  GET 003AF7B0  P0_008A1D90
TRIGger:A:PULse:RUNT:THReshold:LOW                   #0779  SET 003AF7BC  GET 003AF7C8  P0_008A1D90
TRIGger:A:PULse:RUNT:WHEn                            #0780  SET 003AF7D4  GET 003AF7E0  P0_008A53B4
TRIGger:A:PULse:RUNT:WIDth                           #0781  SET 003AF7EC  GET 003AF7F8  P0_008A1D90
TRIGger:A:PULse:SLEWRate:DELTATime                   #0768  SET 003AF6D8  GET 003AF6E4  P0_008A1D90
TRIGger:A:PULse:SLEWRate:POLarity                    #0771  SET 003AF720  GET 003AF72C  P0_008A537C
TRIGger:A:PULse:SLEWRate:SLEWRate                    #0769  SET 003AF6F0  GET 003AF6FC  P0_008A1D90
TRIGger:A:PULse:SLEWRate:THReshold:BOTh              #0772  SET 003AF738                P0_008A539C
TRIGger:A:PULse:SLEWRate:THReshold:HIGH              #0773  SET 003AF744  GET 003AF750  P0_008A1D90
TRIGger:A:PULse:SLEWRate:THReshold:LOW               #0774  SET 003AF75C  GET 003AF768  P0_008A1D90
TRIGger:A:PULse:SLEWRate:WHEn                        #0770  SET 003AF708  GET 003AF714  P0_008A53F0
TRIGger:A:PULse:SOUrce                               #0767  SET 003AF6C0  GET 003AF6CC  P0_008A52B4
TRIGger:A:PULse:WIDth:POLarity                       #0782  SET 003AF804  GET 003AF810  P0_008A537C
TRIGger:A:PULse:WIDth:WHEn                           #0783  SET 003AF81C  GET 003AF828  P0_008A53B4
TRIGger:A:PULse:WIDth:WIDth                          #0784  SET 003AF834  GET 003AF840  P0_008A1D90
TRIGger:A:TYPe                                       #0806  SET 003AFA9C  GET 003AFAA8  P0_008A532C
TRIGger:A:VIDeo:FIELD                                #0789  SET 003AF8AC  GET 003AF8B8  P0_008A5488
TRIGger:A:VIDeo:HDTV:FORMat                          #0786  SET 003AF864  GET 003AF870  P0_008A541C
TRIGger:A:VIDeo:HOLdoff:FIELD                        #0788  SET 003AF894  GET 003AF8A0  P0_008A1D90
TRIGger:A:VIDeo:LINE                                 #0790  SET 003AF8C4  GET 003AF8D0  P1_Int32
TRIGger:A:VIDeo:SOUrce                               #0785  SET 003AF84C  GET 003AF858  P0_008A52B4
TRIGger:A:VIDeo:STANdard                             #0787  SET 003AF87C  GET 003AF888  P0_008A5458
TRIGger:A:VIDeo:SYStem                               #0787  SET 003AF87C  GET 003AF888  P0_008A5458
TRIGger:DELay:ARM:SLOPe                              #0665  SET 003AE6E4  GET 003AE708  P0_008A4320
TRIGger:DELay:ARM:SOURce                             #0664  SET 003AE69C  GET 003AE6C0  P0_008A439C
TRIGger:DELay:TDELay:TIME                            #0669  SET 003AE804  GET 003AE828  P1_Float64
TRIGger:DELay:TRIGger:COUNt                          #0668  SET 003AE7BC  GET 003AE7E0  P1_Int32
TRIGger:DELay:TRIGger:SLOPe                          #0667  SET 003AE774  GET 003AE798  P0_008A4320
TRIGger:DELay:TRIGger:SOURce                         #0666  SET 003AE72C  GET 003AE750  P0_008A439C
TRIGger:EBURst:COUNt                                 #0693  SET 003AEF2C  GET 003AEF6C  P0_008A1D90
TRIGger:EBURst:IDLE                                  #0692  SET 003AEEB0  GET 003AEEF0  P1_Float64
TRIGger:EBURst:SLOPe                                 #0691  SET 003AEE34  GET 003AEE74  P0_008A4320
TRIGger:EBURst:SOURce                                #0694  SET 003AEF88  GET 003AEFAC  P0_008A439C
TRIGger:EDGE:COUPling                                #0685  SET 003AECDC  GET 003AED00  P0_008A42F4
TRIGger:EDGE:LEVel                                   #0686  SET 003AEB84  GET 003AEBE8  P0_008A44EC
TRIGger:EDGE:RANDom                                  #0690  SET 003AEDCC  GET 003AEDF0  P1_BoolNrf
TRIGger:EDGE:REJect                                  #0687  SET 003AED14  GET 003AED20  P0_008A46C4
TRIGger:EDGE:SLOPe                                   #0688  SET 003AED3C  GET 003AED60  P0_008A4344
TRIGger:EDGE:SOURce                                  #0689  SET 003AED84  GET 003AEDA8  P0_008A439C
TRIGger:FORCe                                        #0680  SET 003AEB74
TRIGger:FREQuency                                    #0553                GET 003AD1F4
TRIGger:GLITch:GREaterthan                           #0627  SET 003ADA84  GET 003ADAA8  P1_Float64
TRIGger:GLITch:LESSthan                              #0628  SET 003ADACC  GET 003ADAF0  P1_Float64
TRIGger:GLITch:LEVel                                 #0626  SET 003AD9EC  GET 003ADA50  P0_008A2070
TRIGger:GLITch:POLarity                              #0631  SET 003ADB80  GET 003ADBA4  P0_008A4320
TRIGger:GLITch:QUALifier                             #0629  SET 003ADB14  GET 003ADB38  P0_008A3FF4
TRIGger:GLITch:RANGe                                 #0630  SET 003ADB4C  GET 003ADB60  P1_Float64
TRIGger:GLITch:SOURce                                #0632  SET 003ADBC8  GET 003ADBEC  P0_008A439C
TRIGger:HFReject                                     #0675  SET 003AEA50  GET 003AEA74  P1_BoolNrf
TRIGger:HOLDoff                                      #0676  SET 003AEA88  GET 003AEA94  P1_Float64
TRIGger:LEVel                                        #0681  SET 003AEB84  GET 003AEBE8  P0_008A44EC
TRIGger:LEVel:ASETup                                 #0684  SET 003AECBC
TRIGger:LEVel:HIGH                                   #0682  SET 003AEC0C  GET 003AEC48  P0_008A44EC
TRIGger:LEVel:LOW                                    #0683  SET 003AEC5C  GET 003AEC98  P0_008A44EC
TRIGger:MAIn                                         #0765                GET 003AF69C
TRIGger:MAIn:EDGe                                    #0800                GET 003AFA04
TRIGger:MAIn:EDGe:COUPling                           #0801  SET 003AFA10  GET 003AFA1C  P0_008A5268
TRIGger:MAIn:EDGe:SLOpe                              #0802  SET 003AFA28  GET 003AFA34  P0_008A5294
TRIGger:MAIn:EDGe:SOUrce                             #0803  SET 003AFA40  GET 003AFA4C  P0_008A52B4
TRIGger:MAIn:HOL                                     #0807                GET 003AFAB4
TRIGger:MAIn:HOL:TIMe                                #0808  SET 003AFAC0  GET 003AFAB4  P0_008A1D90
TRIGger:MAIn:HOLDO:VALue                             #0809  SET 003AFAC0  GET 003AFAB4  P0_008A1D90
TRIGger:MAIn:HOLDOFF                                 #0807                GET 003AFAB4
TRIGger:MAIn:HOLDOFF:TIMe                            #0808  SET 003AFAC0  GET 003AFAB4  P0_008A1D90
TRIGger:MAIn:LEVel                                   #0804  SET 003AFA58  GET 003AFA78  P0_008A52FC
TRIGger:MAIn:LOGIc:CLAss                             #0796  SET 003AF9A4  GET 003AF9B0  P0_008A54F0
TRIGger:MAIn:LOGIc:INPUT1:LOGICLevel                 #0794  SET 003AF96C  GET 003AF97C  P0_008A5508
TRIGger:MAIn:LOGIc:INPUT1:SLOpe                      #0792  SET 003AF8FC  GET 003AF90C  P0_008A5294
TRIGger:MAIn:LOGIc:INPUT1:SOUrce                     #0791  SET 003AF8DC  GET 003AF8EC  P0_008A4FC8
TRIGger:MAIn:LOGIc:INPUT1:THReshold                  #0793  SET 003AF91C  GET 003AF95C  P0_008A539C
TRIGger:MAIn:LOGIc:INPUT2:LOGICLevel                 #0794  SET 003AF96C  GET 003AF97C  P0_008A5508
TRIGger:MAIn:LOGIc:INPUT2:SLOpe                      #0792  SET 003AF8FC  GET 003AF90C  P0_008A5294
TRIGger:MAIn:LOGIc:INPUT2:SOUrce                     #0791  SET 003AF8DC  GET 003AF8EC  P0_008A4FC8
TRIGger:MAIn:LOGIc:INPUT2:THReshold                  #0793  SET 003AF91C  GET 003AF95C  P0_008A539C
TRIGger:MAIn:LOGIc:PATtern:DELTATime                 #0795  SET 003AF98C  GET 003AF998  P0_008A1D90
TRIGger:MAIn:LOGIc:PATtern:FUNCtion                  #0798  SET 003AF9D4  GET 003AF9E0  P0_008A54C4
TRIGger:MAIn:LOGIc:PATtern:WHEn                      #0797  SET 003AF9BC  GET 003AF9C8  P0_008A53B4
TRIGger:MAIn:LOGIc:STATE:WHEn                        #0799  SET 003AF9EC  GET 003AF9F8  P0_008A53B4
TRIGger:MAIn:MODe                                    #0805  SET 003AFA84  GET 003AFA90  P0_008A5314
TRIGger:MAIn:PULse:CLAss                             #0766  SET 003AF6A8  GET 003AF6B4  P0_008A535C
TRIGger:MAIn:PULse:RUNT:POLarity                     #0775  SET 003AF774  GET 003AF780  P0_008A537C
TRIGger:MAIn:PULse:RUNT:THReshold                    #0776                GET 003AF78C
TRIGger:MAIn:PULse:RUNT:THReshold:BOTh               #0777  SET 003AF798                P0_008A539C
TRIGger:MAIn:PULse:RUNT:THReshold:HIGH               #0778  SET 003AF7A4  GET 003AF7B0  P0_008A1D90
TRIGger:MAIn:PULse:RUNT:THReshold:LOW                #0779  SET 003AF7BC  GET 003AF7C8  P0_008A1D90
TRIGger:MAIn:PULse:RUNT:WHEn                         #0780  SET 003AF7D4  GET 003AF7E0  P0_008A53B4
TRIGger:MAIn:PULse:RUNT:WIDth                        #0781  SET 003AF7EC  GET 003AF7F8  P0_008A1D90
TRIGger:MAIn:PULse:SLEWRate:DELTATime                #0768  SET 003AF6D8  GET 003AF6E4  P0_008A1D90
TRIGger:MAIn:PULse:SLEWRate:POLarity                 #0771  SET 003AF720  GET 003AF72C  P0_008A537C
TRIGger:MAIn:PULse:SLEWRate:SLEWRate                 #0769  SET 003AF6F0  GET 003AF6FC  P0_008A1D90
TRIGger:MAIn:PULse:SLEWRate:THReshold:BOTh           #0772  SET 003AF738                P0_008A539C
TRIGger:MAIn:PULse:SLEWRate:THReshold:HIGH           #0773  SET 003AF744  GET 003AF750  P0_008A1D90
TRIGger:MAIn:PULse:SLEWRate:THReshold:LOW            #0774  SET 003AF75C  GET 003AF768  P0_008A1D90
TRIGger:MAIn:PULse:SLEWRate:WHEn                     #0770  SET 003AF708  GET 003AF714  P0_008A53F0
TRIGger:MAIn:PULse:SOUrce                            #0767  SET 003AF6C0  GET 003AF6CC  P0_008A52B4
TRIGger:MAIn:PULse:WIDth:POLarity                    #0782  SET 003AF804  GET 003AF810  P0_008A537C
TRIGger:MAIn:PULse:WIDth:WHEn                        #0783  SET 003AF81C  GET 003AF828  P0_008A53B4
TRIGger:MAIn:PULse:WIDth:WIDth                       #0784  SET 003AF834  GET 003AF840  P0_008A1D90
TRIGger:MAIn:TYPe                                    #0806  SET 003AFA9C  GET 003AFAA8  P0_008A532C
TRIGger:MAIn:VIDeo:FIELD                             #0789  SET 003AF8AC  GET 003AF8B8  P0_008A5488
TRIGger:MAIn:VIDeo:HDTV:FORMat                       #0786  SET 003AF864  GET 003AF870  P0_008A541C
TRIGger:MAIn:VIDeo:HOLdoff:FIELD                     #0788  SET 003AF894  GET 003AF8A0  P0_008A1D90
TRIGger:MAIn:VIDeo:LINE                              #0790  SET 003AF8C4  GET 003AF8D0  P1_Int32
TRIGger:MAIn:VIDeo:SOUrce                            #0785  SET 003AF84C  GET 003AF858  P0_008A52B4
TRIGger:MAIn:VIDeo:STANdard                          #0787  SET 003AF87C  GET 003AF888  P0_008A5458
TRIGger:MAIn:VIDeo:SYStem                            #0787  SET 003AF87C  GET 003AF888  P0_008A5458
TRIGger:MODE                                         #0677  SET 003AEAA0  GET 003AEAC0  P0_008A4644
TRIGger:NREJect                                      #0679  SET 003AEB2C  GET 003AEB50  P1_BoolNrf
TRIGger:OR                                           #0663  SET 003AE674  GET 003AE680  P1_String
TRIGger:PATTern                                      #0623  SET 003AD924  GET 003AD978  P1_String
TRIGger:PATTern:FORMat                               #0624  SET 003AD98C  GET 003AD998  P0_008A4298
TRIGger:PATTern:GREaterthan                          #0627  SET 003ADA84  GET 003ADAA8  P1_Float64
TRIGger:PATTern:LESSthan                             #0628  SET 003ADACC  GET 003ADAF0  P1_Float64
TRIGger:PATTern:QUALifier                            #0625  SET 003AD9B4  GET 003AD9D8  P0_008A3FBC
TRIGger:PATTern:RANGe                                #0630  SET 003ADB4C  GET 003ADB60  P1_Float64
TRIGger:RUNT:POLarity                                #0633  SET 003ADC30  GET 003ADC70  P0_008A4344
TRIGger:RUNT:QUALifier                               #0634  SET 003ADCAC  GET 003ADCEC  P0_008A3FF4
TRIGger:RUNT:SOURce                                  #0636  SET 003ADDA4  GET 003ADDE4  P0_008A439C
TRIGger:RUNT:TIME                                    #0635  SET 003ADD28  GET 003ADD68  P1_Float64
TRIGger:SEQuence:COUNt                               #0646  SET 003AE080  GET 003AE0C0  P1_Int32
TRIGger:SEQuence:EDGE1                               #0647  SET 003AE0CC  GET 003AE0E8  P0_008A46F0  <1>
TRIGger:SEQuence:EDGE2                               #0647  SET 003AE0CC  GET 003AE0E8  P0_008A46F0  <2>
TRIGger:SEQuence:FIND                                #0648  SET 003AE0FC  GET 003AE150  P0_008A4020
TRIGger:SEQuence:PATT1                               #0649  SET 003AE164  GET 003AE174  P1_String    <1>
TRIGger:SEQuence:PATT2                               #0649  SET 003AE164  GET 003AE174  P1_String    <2>
TRIGger:SEQuence:PATTERN1                            #0649  SET 003AE164  GET 003AE174  P1_String    <1>
TRIGger:SEQuence:PATTERN2                            #0649  SET 003AE164  GET 003AE174  P1_String    <2>
TRIGger:SEQuence:RESet                               #0650  SET 003AE184  GET 003AE1D8  P0_008A409C
TRIGger:SEQuence:TIMer                               #0651  SET 003AE21C  GET 003AE25C  P1_Float64
TRIGger:SEQuence:TRIGger                             #0652  SET 003AE268  GET 003AE2BC  P0_008A4044
TRIGger:SETup                                        #0674                GET 003AEA2C
TRIGger:SHOLd:SLOPe                                  #0641  SET 003ADF20  GET 003ADF44  P0_008A4320
TRIGger:SHOLd:SOURce:CLOCk                           #0644  SET 003ADFE8  GET 003AE008  P0_008A439C
TRIGger:SHOLd:SOURce:DATA                            #0645  SET 003AE01C  GET 003AE03C  P0_008A439C
TRIGger:SHOLd:TIME:HOLD                              #0643  SET 003ADFB0  GET 003ADFD4  P1_Float64
TRIGger:SHOLd:TIME:SETup                             #0642  SET 003ADF68  GET 003ADF8C  P1_Float64
TRIGger:SWEep                                        #0678  SET 003AEAE4  GET 003AEB08  P0_008A437C
TRIGger:THReshold                                    #0695  SET 003AEFC0  GET 003AF004  P0_008A4854
TRIGger:TRANsition:QUALifier                         #0638  SET 003ADE48  GET 003ADE6C  P0_008A3FF4
TRIGger:TRANsition:SLOPe                             #0637  SET 003ADE00  GET 003ADE24  P0_008A4320
TRIGger:TRANsition:SOURce                            #0640  SET 003ADED8  GET 003ADEFC  P0_008A439C
TRIGger:TRANsition:TIME                              #0639  SET 003ADE90  GET 003ADEB4  P1_Float64
TRIGger:TV:LINe                                      #0653  SET 003AE2E0  GET 003AE304  P1_Int32
TRIGger:TV:MODE                                      #0654  SET 003AE328  GET 003AE34C  P0_008A40FC
TRIGger:TV:POLarity                                  #0655  SET 003AE370  GET 003AE394  P0_008A4320
TRIGger:TV:RAW                                       #0658  SET 003AE42C  GET 003AE450  P1_BoolNrf
TRIGger:TV:SOURce                                    #0657  SET 003AE400  GET 003AE410  P0_008A41A0
TRIGger:TV:STANdard                                  #0656  SET 003AE3B8  GET 003AE3DC  P0_008A420C
TRIGger:TV:TVMode                                    #0654  SET 003AE328  GET 003AE34C  P0_008A40FC
TRIGger:TV:UDTV:ENUMber                              #0659  SET 003AE498  GET 003AE4DC  P1_Int32
TRIGger:TV:UDTV:HSYNc                                #0660  SET 003AE51C  GET 003AE560  P1_BoolNrf
TRIGger:TV:UDTV:HTIMe                                #0661  SET 003AE5A0  GET 003AE5E4  P1_Float64
TRIGger:TV:UDTV:PGTHan                               #0662  SET 003AE624  GET 003AE668  P1_Float64
TRIGger:USB:SOURce:DMINus                            #0672  SET 003AE964  GET 003AE9A4  P0_008A439C
TRIGger:USB:SOURce:DPLus                             #0673  SET 003AE9E0  GET 003AEA20  P0_008A439C
TRIGger:USB:SPEed                                    #0670  SET 003AE86C  GET 003AE8AC  P0_008A42DC
TRIGger:USB:TRIGger                                  #0671  SET 003AE8E8  GET 003AE928  P0_008A42B0
TST                                                  #0014                GET 003A4290
VERBose                                              #0763  SET 003AF67C  GET 003AF68C  P1_BoolNrf
VERSion                                              #0303                GET 003A8D18
VIEW                                                 #0302  SET 003A8D0C  GET 003A8CEC  P0_008A31FC
WAI                                                  #0015  SET 003A429C
WAVeform:BYTeorder                                   #0697  SET 003AF048  GET 003AF054  P0_008A491C
WAVeform:COUNt                                       #0698                GET 003AF060
WAVeform:DATA                                        #0699                GET 003AF07C
WAVeform:FORMat                                      #0700  SET 003AF08C  GET 003AF098  P0_008A48E0
WAVeform:POINts                                      #0701  SET 003AF0A4  GET 003AF0DC  P0_008A4924
WAVeform:POINts:DECimation                           #0702  SET 003AF100  GET 003AF10C  P0_008A1D90
WAVeform:POINts:MODE                                 #0703  SET 003AF118  GET 003AF124  P0_008A4924
WAVeform:PREamble                                    #0704                GET 003AF130
WAVeform:SEGMented:COUNt                             #0716                GET 003AF258
WAVeform:SEGMented:TTAG                              #0717                GET 003AF278
WAVeform:SETup                                       #0696                GET 003AF030
WAVeform:SOURce                                      #0705  SET 003AF1A4  GET 003AF1B0  P0_008A4948
WAVeform:SOURce:SUBSource                            #0706  SET 003AF1BC  GET 003AF1C8  P0_008A4A58
WAVeform:TYPE                                        #0707                GET 003AF1D4
WAVeform:UNSigned                                    #0708  SET 003AF1E0  GET 003AF1EC  P1_BoolNrf
WAVeform:VEXPand                                     #0545  SET 003AD11C  GET 003AD140  P0_008A3E9C
WAVeform:VIEW                                        #0709  SET 003AF1F8  GET 003AF204  P0_008A4904
WAVeform:XINCrement                                  #0710                GET 003AF210
WAVeform:XORigin                                     #0711                GET 003AF21C
WAVeform:XREFerence                                  #0712                GET 003AF228
WAVeform:YINCrement                                  #0713                GET 003AF234
WAVeform:YORigin                                     #0714                GET 003AF240
WAVeform:YREFerence                                  #0715                GET 003AF24C
WFMPre:BIT_Nr                                        #0839  SET 003AFDA0  GET 003AFDAC  P0_008A1D90
WFMPre:BN_Fmt                                        #0841  SET 003AFDB8  GET 003AFDC4  P0_008A5618
WFMPre:BYT_Nr                                        #0840  SET 003AFD40  GET 003AFD4C  P0_008A1D90
WFMPre:BYT_Or                                        #0842  SET 003AF048  GET 003AF054  P0_008A5630
WFMPre:CH1:NR_Pt                                     #0854  SET 003AFE90  GET 003AFEA0  P0_008A1D90
WFMPre:CH1:PT_Fmt                                    #0855  SET 003AFEB0  GET 003AFEC0  P0_008A5660
WFMPre:CH1:PT_Off                                    #0856  SET 003AFED0  GET 003AFEE0  P0_008A1D90
WFMPre:CH1:XINcr                                     #0857  SET 003AFEF0  GET 003AFF00  P0_008A1D90
WFMPre:CH1:XZEro                                     #0858  SET 003AFF10  GET 003AFF20  P0_008A1D90
WFMPre:CH1:YMUlt                                     #0859  SET 003AFF30  GET 003AFF40  P0_008A1D90
WFMPre:CH1:YOFf                                      #0860  SET 003AFF50  GET 003AFF60  P0_008A1D90
WFMPre:CH1:YZEro                                     #0861  SET 003AFF70  GET 003AFF80  P0_008A1D90
WFMPre:CH2:NR_Pt                                     #0854  SET 003AFE90  GET 003AFEA0  P0_008A1D90
WFMPre:CH2:PT_Fmt                                    #0855  SET 003AFEB0  GET 003AFEC0  P0_008A5660
WFMPre:CH2:PT_Off                                    #0856  SET 003AFED0  GET 003AFEE0  P0_008A1D90
WFMPre:CH2:XINcr                                     #0857  SET 003AFEF0  GET 003AFF00  P0_008A1D90
WFMPre:CH2:XZEro                                     #0858  SET 003AFF10  GET 003AFF20  P0_008A1D90
WFMPre:CH2:YMUlt                                     #0859  SET 003AFF30  GET 003AFF40  P0_008A1D90
WFMPre:CH2:YOFf                                      #0860  SET 003AFF50  GET 003AFF60  P0_008A1D90
WFMPre:CH2:YZEro                                     #0861  SET 003AFF70  GET 003AFF80  P0_008A1D90
WFMPre:CH3:NR_Pt                                     #0854  SET 003AFE90  GET 003AFEA0  P0_008A1D90
WFMPre:CH3:PT_Fmt                                    #0855  SET 003AFEB0  GET 003AFEC0  P0_008A5660
WFMPre:CH3:PT_Off                                    #0856  SET 003AFED0  GET 003AFEE0  P0_008A1D90
WFMPre:CH3:XINcr                                     #0857  SET 003AFEF0  GET 003AFF00  P0_008A1D90
WFMPre:CH3:XZEro                                     #0858  SET 003AFF10  GET 003AFF20  P0_008A1D90
WFMPre:CH3:YMUlt                                     #0859  SET 003AFF30  GET 003AFF40  P0_008A1D90
WFMPre:CH3:YOFf                                      #0860  SET 003AFF50  GET 003AFF60  P0_008A1D90
WFMPre:CH3:YZEro                                     #0861  SET 003AFF70  GET 003AFF80  P0_008A1D90
WFMPre:CH4:NR_Pt                                     #0854  SET 003AFE90  GET 003AFEA0  P0_008A1D90
WFMPre:CH4:PT_Fmt                                    #0855  SET 003AFEB0  GET 003AFEC0  P0_008A5660
WFMPre:CH4:PT_Off                                    #0856  SET 003AFED0  GET 003AFEE0  P0_008A1D90
WFMPre:CH4:XINcr                                     #0857  SET 003AFEF0  GET 003AFF00  P0_008A1D90
WFMPre:CH4:XZEro                                     #0858  SET 003AFF10  GET 003AFF20  P0_008A1D90
WFMPre:CH4:YMUlt                                     #0859  SET 003AFF30  GET 003AFF40  P0_008A1D90
WFMPre:CH4:YOFf                                      #0860  SET 003AFF50  GET 003AFF60  P0_008A1D90
WFMPre:CH4:YZEro                                     #0861  SET 003AFF70  GET 003AFF80  P0_008A1D90
WFMPre:ENCdg                                         #0843  SET 003AFDD0  GET 003AFDDC  P0_008A5648
WFMPre:MATH1:NR_Pt                                   #0854  SET 003AFE90  GET 003AFEA0  P0_008A1D90
WFMPre:MATH1:PT_Fmt                                  #0855  SET 003AFEB0  GET 003AFEC0  P0_008A5660
WFMPre:MATH1:PT_Off                                  #0856  SET 003AFED0  GET 003AFEE0  P0_008A1D90
WFMPre:MATH1:XINcr                                   #0857  SET 003AFEF0  GET 003AFF00  P0_008A1D90
WFMPre:MATH1:XZEro                                   #0858  SET 003AFF10  GET 003AFF20  P0_008A1D90
WFMPre:MATH1:YMUlt                                   #0859  SET 003AFF30  GET 003AFF40  P0_008A1D90
WFMPre:MATH1:YOFf                                    #0860  SET 003AFF50  GET 003AFF60  P0_008A1D90
WFMPre:MATH1:YZEro                                   #0861  SET 003AFF70  GET 003AFF80  P0_008A1D90
WFMPre:MATH:NR_Pt                                    #0854  SET 003AFE90  GET 003AFEA0  P0_008A1D90
WFMPre:MATH:PT_Fmt                                   #0855  SET 003AFEB0  GET 003AFEC0  P0_008A5660
WFMPre:MATH:PT_Off                                   #0856  SET 003AFED0  GET 003AFEE0  P0_008A1D90
WFMPre:MATH:XINcr                                    #0857  SET 003AFEF0  GET 003AFF00  P0_008A1D90
WFMPre:MATH:XZEro                                    #0858  SET 003AFF10  GET 003AFF20  P0_008A1D90
WFMPre:MATH:YMUlt                                    #0859  SET 003AFF30  GET 003AFF40  P0_008A1D90
WFMPre:MATH:YOFf                                     #0860  SET 003AFF50  GET 003AFF60  P0_008A1D90
WFMPre:MATH:YZEro                                    #0861  SET 003AFF70  GET 003AFF80  P0_008A1D90
WFMPre:NR_Pt                                         #0851  SET 003AFE54  GET 003AFE60  P0_008A1D90
WFMPre:PT_Fmt                                        #0845  SET 003AFE00  GET 003AFE0C  P0_008A5660
WFMPre:PT_Off                                        #0844  SET 003AFDE8  GET 003AFDF4  P0_008A1D90
WFMPre:XINcr                                         #0846  SET 003AFE18  GET 003AF210  P0_008A1D90
WFMPre:XMUlt                                         #0847  SET 003AFE18  GET 003AF210  P0_008A1D90
WFMPre:XOFf                                          #0848  SET 003AFE24  GET 003AFE30  P0_008A1D90
WFMPre:XZEro                                         #0849  SET 003AFE3C  GET 003AF21C  P0_008A1D90
WFMPre:YMUlt                                         #0850  SET 003AFE48  GET 003AF234  P0_008A1D90
WFMPre:YOFf                                          #0852  SET 003AFE6C  GET 003AFE78  P0_008A1D90
WFMPre:YZEro                                         #0853  SET 003AFE84  GET 003AF240  P0_008A1D90
WGEN                                                 #0887                GET 003B02C8
WGEN:ARBitrary:BYTeorder                             #0907  SET 003B094C  GET 003B0958  P0_008A4BB4
WGEN:ARBitrary:DATA                                  #0913  SET 003B0A70                P2_Float32
WGEN:ARBitrary:DATA:ATTRibute:POINts                 #0910                GET 003B0A28
WGEN:ARBitrary:DATA:CLEar                            #0911  SET 003B0A64
WGEN:ARBitrary:DATA:DAC                              #0914  SET 003B0A74                P2_Int16
WGEN:ARBitrary:DATA:FOO                              #0912  SET 003B0A6C                P2_Int16
WGEN:ARBitrary:DATA:POINt                            #0915  SET 003B0AA8  GET 003B0AE8  P0_008A1D90
WGEN:ARBitrary:DATA:VOLTage                          #0916  SET 003B0B24  GET 003B0B64  P1_Float64
WGEN:ARBitrary:INTerpolate                           #0908  SET 003B0994  GET 003B09D4  P1_BoolNrf
WGEN:ARBitrary:STORe                                 #0909  SET 003B09E0                P0_008A4C04
WGEN:FREQuency                                       #0896  SET 003B0640  GET 003B0684  P1_Float64
WGEN:FUNCtion                                        #0892  SET 003B0430  GET 003B0474  P0_008A4B48
WGEN:FUNCtion:PULSe:WIDTh                            #0894  SET 003B0538  GET 003B057C  P1_Float64
WGEN:FUNCtion:RAMP:SYMMetry                          #0895  SET 003B05BC  GET 003B0600  P0_008A1D90
WGEN:FUNCtion:SQUare:DCYCle                          #0893  SET 003B04B4  GET 003B04F8  P0_008A1D90
WGEN:MODulation:AM:DEPTh                             #0923  SET 003B0EBC  GET 003B0F00  P0_008A1D90
WGEN:MODulation:AM:FREQuency                         #0922  SET 003B0E38  GET 003B0E7C  P1_Float64
WGEN:MODulation:FM:DEViation                         #0925  SET 003B0FC4  GET 003B1008  P1_Float64
WGEN:MODulation:FM:FREQuency                         #0924  SET 003B0F40  GET 003B0F84  P1_Float64
WGEN:MODulation:FSKey:FREQuency                      #0926  SET 003B1048  GET 003B108C  P1_Float64
WGEN:MODulation:FSKey:RATE                           #0927  SET 003B10CC  GET 003B1110  P1_Float64
WGEN:MODulation:FUNCtion                             #0920  SET 003B0D30  GET 003B0D74  P0_008A4B48
WGEN:MODulation:FUNCtion:RAMP:SYMMetry               #0921  SET 003B0DB4  GET 003B0DF8  P0_008A1D90
WGEN:MODulation:NOISe                                #0917  SET 003B0BA4  GET 003B0BE8  P0_008A1D90
WGEN:MODulation:STATe                                #0918  SET 003B0C28  GET 003B0C6C  P1_BoolNrf
WGEN:MODulation:TYPE                                 #0919  SET 003B0CAC  GET 003B0CF0  P0_008A4BCC
WGEN:OUTPut                                          #0889  SET 003B0318  GET 003B0324  P1_BoolNrf
WGEN:OUTPut:LOAD                                     #0890  SET 003B0364  GET 003B03A8  P0_008A4B9C
WGEN:OUTPut:POLarity                                 #0891  SET 003B03C4  GET 003B03E8  P0_008A4BEC
WGEN:PERiod                                          #0897  SET 003B0690  GET 003B06DC  P0_008A1D90
WGEN:RST                                             #0888  SET 003B0310
WGEN:VOLTage                                         #0898  SET 003B071C  GET 003B0760  P1_Float64
WGEN:VOLTage:CMOS2                                   #0905  SET 003B0908
WGEN:VOLTage:CMOS3                                   #0904  SET 003B08CC
WGEN:VOLTage:CMOS5                                   #0903  SET 003B0890
WGEN:VOLTage:ECL                                     #0906  SET 003B0944
WGEN:VOLTage:HIGH                                    #0900  SET 003B07F0  GET 003B07FC  P1_Float64
WGEN:VOLTage:LOW                                     #0901  SET 003B0808  GET 003B0814  P1_Float64
WGEN:VOLTage:OFFSet                                  #0899  SET 003B07A0  GET 003B07E4  P1_Float64
WGEN:VOLTage:TTL                                     #0902  SET 003B0854
WMEM1:CLEar                                          #0935  SET 003B1294
WMEM1:COMPare                                        #0936                GET 003B12A4
WMEM1:DISPlay                                        #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEM1:LABel                                          #0934  SET 003B1264  GET 003B1274  P1_String
WMEM1:SAVE                                           #0933  SET 003B1254                P0_008A4CD8
WMEM1:SKEW                                           #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEM1:YOFFset                                        #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEM1:YRANge                                         #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEM1:YSCale                                         #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEM2:CLEar                                          #0935  SET 003B1294
WMEM2:COMPare                                        #0936                GET 003B12A4
WMEM2:DISPlay                                        #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEM2:LABel                                          #0934  SET 003B1264  GET 003B1274  P1_String
WMEM2:SAVE                                           #0933  SET 003B1254                P0_008A4CD8
WMEM2:SKEW                                           #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEM2:YOFFset                                        #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEM2:YRANge                                         #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEM2:YSCale                                         #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEM3:CLEar                                          #0935  SET 003B1294
WMEM3:COMPare                                        #0936                GET 003B12A4
WMEM3:DISPlay                                        #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEM3:LABel                                          #0934  SET 003B1264  GET 003B1274  P1_String
WMEM3:SAVE                                           #0933  SET 003B1254                P0_008A4CD8
WMEM3:SKEW                                           #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEM3:YOFFset                                        #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEM3:YRANge                                         #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEM3:YSCale                                         #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEM4:CLEar                                          #0935  SET 003B1294
WMEM4:COMPare                                        #0936                GET 003B12A4
WMEM4:DISPlay                                        #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEM4:LABel                                          #0934  SET 003B1264  GET 003B1274  P1_String
WMEM4:SAVE                                           #0933  SET 003B1254                P0_008A4CD8
WMEM4:SKEW                                           #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEM4:YOFFset                                        #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEM4:YRANge                                         #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEM4:YSCale                                         #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEMORY1:CLEar                                       #0935  SET 003B1294
WMEMORY1:COMPare                                     #0936                GET 003B12A4
WMEMORY1:DISPlay                                     #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEMORY1:LABel                                       #0934  SET 003B1264  GET 003B1274  P1_String
WMEMORY1:SAVE                                        #0933  SET 003B1254                P0_008A4CD8
WMEMORY1:SKEW                                        #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEMORY1:YOFFset                                     #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEMORY1:YRANge                                      #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEMORY1:YSCale                                      #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEMORY2:CLEar                                       #0935  SET 003B1294
WMEMORY2:COMPare                                     #0936                GET 003B12A4
WMEMORY2:DISPlay                                     #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEMORY2:LABel                                       #0934  SET 003B1264  GET 003B1274  P1_String
WMEMORY2:SAVE                                        #0933  SET 003B1254                P0_008A4CD8
WMEMORY2:SKEW                                        #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEMORY2:YOFFset                                     #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEMORY2:YRANge                                      #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEMORY2:YSCale                                      #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEMORY3:CLEar                                       #0935  SET 003B1294
WMEMORY3:COMPare                                     #0936                GET 003B12A4
WMEMORY3:DISPlay                                     #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEMORY3:LABel                                       #0934  SET 003B1264  GET 003B1274  P1_String
WMEMORY3:SAVE                                        #0933  SET 003B1254                P0_008A4CD8
WMEMORY3:SKEW                                        #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEMORY3:YOFFset                                     #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEMORY3:YRANge                                      #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEMORY3:YSCale                                      #0928  SET 003B111C  GET 003B1140  P0_008A1D90
WMEMORY4:CLEar                                       #0935  SET 003B1294
WMEMORY4:COMPare                                     #0936                GET 003B12A4
WMEMORY4:DISPlay                                     #0931  SET 003B11D4  GET 003B11F8  P1_BoolNrf
WMEMORY4:LABel                                       #0934  SET 003B1264  GET 003B1274  P1_String
WMEMORY4:SAVE                                        #0933  SET 003B1254                P0_008A4CD8
WMEMORY4:SKEW                                        #0932  SET 003B121C  GET 003B1240  P1_Float64
WMEMORY4:YOFFset                                     #0930  SET 003B119C  GET 003B11C0  P1_Float64
WMEMORY4:YRANge                                      #0929  SET 003B1154  GET 003B1178  P0_008A1D90
WMEMORY4:YSCale                                      #0928  SET 003B111C  GET 003B1140  P0_008A1D90
ZOOm:HORizontal:POSition                             #0737  SET 003AF428  GET 003AF434  P0_008A1D90
ZOOm:HORizontal:SCAle                                #0621  SET 003AD8A4  GET 003AD8C8  P0_008A1D90
ZOOm:STATE                                           #0738  SET 003AF440  GET 003AF44C  P1_BoolNrf
_TRG                                                 #0013  SET 003A428C
```

```
008A1D90     1 - MINimum
008A1D90     2 - MAXimum
-----------------------------------
008A1DA8     0 - DISable
008A1DA8     1 - AUTO
-----------------------------------
008A1DBC     1 - RTIMe
008A1DBC     1 - REALtime
008A1DBC     0 - ETIMe
008A1DBC     2 - SEGMented
-----------------------------------
008A1DE0     1 - AUTO
-----------------------------------
008A1DF0     0 - OFF
008A1DF0     1 - OUT
008A1DF0     2 - IN
-----------------------------------
008A1E10     1 - AUTO
008A1E10     1 - MAX
-----------------------------------
008A1E28     0 - NORMal
008A1E28     1 - PEAK
008A1E28     2 - AVERage
008A1E28     3 - HRESolution
008A1E28     4 - REALtime
-----------------------------------
008A1E54     0 - OFF
008A1E54     1 - LINear
008A1E54     2 - CIRCular
-----------------------------------
008A1E74     0 - SWEep
008A1E74     1 - SINGle
-----------------------------------
008A1ED0     0 - NONE
008A1ED0     1 - ALL
008A1ED0     2 - GAIN
008A1ED0     3 - PHASe
-----------------------------------
008A1EF4     0 - OFF
008A1EF4     1 - TRIGgers
008A1EF4     4 - MASK
008A1EF4     5 - WAVEgen
-----------------------------------
008A1F18     1 - VOLT
008A1F18    12 - AMPere
008A1F18    13 - WATT
008A1F18     0 - UNKNown
-----------------------------------
008A1F3C     0 - FIFTy
008A1F3C     0 - DC50
008A1F3C     1 - ONEMeg
008A1F3C     2 - SEVENtyfive
008A1F3C     3 - OTHer
-----------------------------------
008A1F68     0 - X1
008A1F68     1 - X10
008A1F68     2 - X20
008A1F68     4 - X100
-----------------------------------
008A1FA0     0 - SINGle
008A1FA0     1 - DIFFerential
-----------------------------------
008A1FB4     1 - SEND0
008A1FB4     2 - DIFF0
008A1FB4     3 - SEND6
008A1FB4     4 - DIFF6
008A1FB4     5 - SEND12
008A1FB4     6 - DIFF12
008A1FB4     7 - SEND20
008A1FB4     8 - DIFF20
008A1FB4     0 - NONE
-----------------------------------
008A2008    61 - P5205
008A2008    62 - P5210
008A2008    63 - P6205
008A2008    64 - P6241
008A2008    65 - P6243
008A2008    66 - P6245
008A2008    67 - P6246
008A2008    68 - P6247
008A2008    69 - P6248
008A2008    70 - P6249
008A2008    71 - P6250
008A2008    72 - P6251
008A2008    73 - P670X
008A2008    74 - P671X
008A2008    75 - TCP202
-----------------------------------
008A2070     1 - CMOS
008A2070     2 - ECL
008A2070     0 - TTL
-----------------------------------
008A2090     0 - SMALl
008A2090     1 - MEDium
008A2090     2 - LARGe
-----------------------------------
008A20B0     0 - MINimum
008A20B0     1 - INFinite
-----------------------------------
008A20C8    14 - CH1
008A20C8    16 - CH2
008A20C8    18 - CH3
008A20C8    20 - CH4
008A20C8    28 - DIG
008A20C8    35 - MATH
008A20C8    50 - REF
008A20C8    90 - MARKer
008A20C8    70 - WHITe
008A20C8    77 - RED
-----------------------------------
008A2110     0 - OPAQue
008A2110     1 - INVerted
008A2110     2 - TRANsparent
-----------------------------------
008A2130     0 - OFF
008A2130     0 - MAX
-----------------------------------
008A2148     0 - OFF
008A2148     1 - SBUS1
008A2148     1 - ON
008A2148     2 - SBUS2
008A2148     5 - ALL
-----------------------------------
008A2174     0 - TRIGger
008A2174     1 - PREVious
-----------------------------------
008A218C     0 - ACRMs
008A218C     1 - DC
008A218C     2 - DCRMs
008A218C     3 - FREQuency
-----------------------------------
008A21B0     0 - ADD
008A21B0     1 - SUBTract
008A21B0     2 - MULTiply
008A21B0    23 - PMULtiply
008A21B0     3 - DIVide
008A21B0     5 - INTegrate
008A21B0     4 - DIFF
008A21B0     6 - FFT
008A21B0     6 - FFTMagnitude
008A21B0     7 - FFTPhase
008A21B0     8 - SQRT
008A21B0     9 - SQUare
008A21B0    10 - ABSolute
008A21B0    11 - LOG
008A21B0    12 - LN
008A21B0    13 - EXP
008A21B0    14 - TEN
008A21B0    15 - LOWPass
008A21B0    16 - HIGHpass
008A21B0    17 - LINear
008A21B0    20 - MAGNify
008A21B0    18 - TRENd
008A21B0    19 - MLOG
008A21B0    21 - BTIMing
008A21B0    22 - BSTate
-----------------------------------
008A2254     0 - ADD
008A2254     1 - SUBTract
008A2254     2 - MULTiply
008A2254    23 - PMULtiply
-----------------------------------
008A2278     3 - BHARris
008A2278     1 - FLATtop
008A2278     2 - HANNing
008A2278     0 - RECTangular
008A2278     0 - NONE
-----------------------------------
008A22A4     0 - DECibel
008A22A4     1 - VRMS
008A22A4     2 - RADians
008A22A4     3 - DEGRees
-----------------------------------
008A22C8     0 - CHAN1
008A22C8     0 - CHANNEL1
008A22C8     0 - ANAL1
008A22C8     0 - ANALOG1
008A22C8     1 - CHAN2
008A22C8     1 - CHANNEL2
008A22C8     1 - ANAL2
008A22C8     1 - ANALOG2
008A22C8     2 - CHAN3
008A22C8     2 - CHANNEL3
008A22C8     2 - ANAL3
008A22C8     2 - ANALOG3
008A22C8     3 - CHAN4
008A22C8     3 - CHANNEL4
008A22C8     3 - ANAL4
008A22C8     3 - ANALOG4
008A22C8    26 - GOFT
008A22C8    25 - ADD
008A22C8    27 - SUBTract
008A22C8    28 - MULTiply
008A22C8 65535 - NONE
008A22C8    29 - BUS1
008A22C8    30 - BUS2
-----------------------------------
008A2360     0 - FREQuency
008A2360     1 - PERiod
008A2360     5 - DUTYcycle
008A2360     2 - PWIDth
008A2360     3 - NWIDth
008A2360    42 - VRATio
008A2360    20 - VAVerage
008A2360    29 - ACRMs
008A2360    30 - RISetime
008A2360    31 - FALLtime
-----------------------------------
008A23A8     1 - VOLT
008A23A8    12 - AMPere
008A23A8     8 - OHMS
008A23A8    10 - DECibel
008A23A8    13 - WATT
008A23A8    14 - CELSius
008A23A8    15 - PERCent
008A23A8    30 - INDuctance
008A23A8    31 - CAPacitance
008A23A8    32 - DEGRee
008A23A8    33 - NONE
008A23A8     0 - UNKNown
-----------------------------------
008A23FC     0 - CHAN1
008A23FC     0 - CHANNEL1
008A23FC     0 - ANAL1
008A23FC     0 - ANALOG1
008A23FC     1 - CHAN2
008A23FC     1 - CHANNEL2
008A23FC     1 - ANAL2
008A23FC     1 - ANALOG2
008A23FC     2 - CHAN3
008A23FC     2 - CHANNEL3
008A23FC     2 - ANAL3
008A23FC     2 - ANALOG3
008A23FC     3 - CHAN4
008A23FC     3 - CHANNEL4
008A23FC     3 - ANAL4
008A23FC     3 - ANALOG4
008A23FC     9 - DIG0
008A23FC     9 - DIGITAL0
008A23FC    10 - DIG1
008A23FC    10 - DIGITAL1
008A23FC    11 - DIG2
008A23FC    11 - DIGITAL2
008A23FC    12 - DIG3
008A23FC    12 - DIGITAL3
008A23FC    13 - DIG4
008A23FC    13 - DIGITAL4
008A23FC    14 - DIG5
008A23FC    14 - DIGITAL5
008A23FC    15 - DIG6
008A23FC    15 - DIGITAL6
008A23FC    16 - DIG7
008A23FC    16 - DIGITAL7
008A23FC    17 - DIG8
008A23FC    17 - DIGITAL8
008A23FC    18 - DIG9
008A23FC    18 - DIGITAL9
008A23FC    19 - DIG10
008A23FC    19 - DIGITAL10
008A23FC    20 - DIG11
008A23FC    20 - DIGITAL11
008A23FC    21 - DIG12
008A23FC    21 - DIGITAL12
008A23FC    22 - DIG13
008A23FC    22 - DIGITAL13
008A23FC    23 - DIG14
008A23FC    23 - DIGITAL14
008A23FC    24 - DIG15
008A23FC    24 - DIGITAL15
008A23FC 65535 - NONE
-----------------------------------
008A2530     1 - POSitive
008A2530     1 - RISing
008A2530     0 - NEGative
008A2530     0 - FALLing
008A2530     3 - EITHer
008A2530     3 - BOTH
-----------------------------------
008A2560     1 - TRIGger
008A2560     0 - DISPlay
-----------------------------------
008A2578    14 - CENTronics
008A2578    14 - PRINter
008A2578     3 - FLOPpy
008A2578     3 - DISK
-----------------------------------
008A259C     6 - BMP
008A259C     5 - BMP8bit
008A259C     7 - PNG
-----------------------------------
008A25BC     1 - LANDscape
008A25BC     1 - LAN
008A25BC     0 - PORTrait
008A25BC     0 - PORTR
-----------------------------------
008A25E0     0 - NET0
008A25E0     1 - NET1
-----------------------------------
008A25F8     0 - OFF
008A25F8     1 - MANual
008A25F8     2 - WAVeform
008A25F8     5 - MEASurement
-----------------------------------
008A261C     0 - CHAN1
008A261C     0 - CHANNEL1
008A261C     0 - ANAL1
008A261C     0 - ANALOG1
008A261C     1 - CHAN2
008A261C     1 - CHANNEL2
008A261C     1 - ANAL2
008A261C     1 - ANALOG2
008A261C     2 - CHAN3
008A261C     2 - CHANNEL3
008A261C     2 - ANAL3
008A261C     2 - ANALOG3
008A261C     3 - CHAN4
008A261C     3 - CHANNEL4
008A261C     3 - ANAL4
008A261C     3 - ANALOG4
008A261C     9 - DIG0
008A261C     9 - DIGITAL0
008A261C    10 - DIG1
008A261C    10 - DIGITAL1
008A261C    11 - DIG2
008A261C    11 - DIGITAL2
008A261C    12 - DIG3
008A261C    12 - DIGITAL3
008A261C    13 - DIG4
008A261C    13 - DIGITAL4
008A261C    14 - DIG5
008A261C    14 - DIGITAL5
008A261C    15 - DIG6
008A261C    15 - DIGITAL6
008A261C    16 - DIG7
008A261C    16 - DIGITAL7
008A261C    17 - DIG8
008A261C    17 - DIGITAL8
008A261C    18 - DIG9
008A261C    18 - DIGITAL9
008A261C    19 - DIG10
008A261C    19 - DIGITAL10
008A261C    20 - DIG11
008A261C    20 - DIGITAL11
008A261C    21 - DIG12
008A261C    21 - DIGITAL12
008A261C    22 - DIG13
008A261C    22 - DIGITAL13
008A261C    23 - DIG14
008A261C    23 - DIGITAL14
008A261C    24 - DIG15
008A261C    24 - DIGITAL15
008A261C    25 - FUNC
008A261C    25 - FUNCTION
008A261C    25 - FUNC1
008A261C    25 - FUNCTION1
008A261C    25 - MATH
008A261C    26 - FUNC2
008A261C    26 - FUNCTION2
008A261C    27 - FFT
008A261C    35 - WMEM1
008A261C    35 - WMEMORY1
008A261C    36 - WMEM2
008A261C    36 - WMEMORY2
008A261C    37 - WMEM3
008A261C    37 - WMEMORY3
008A261C    38 - WMEM4
008A261C    38 - WMEMORY4
008A261C     4 - EXTernal
008A261C 65535 - NONE
-----------------------------------
008A27B4     0 - SEConds
008A27B4     1 - DEGRees
008A27B4     2 - PERCent
008A27B4     3 - HERTz
-----------------------------------
008A27D8     0 - BASE
008A27D8     1 - PERCent
-----------------------------------
008A27F0     1 - CURRent
008A27F0     0 - DIVisions
-----------------------------------
008A2808     0 - FORever
008A2808     2 - TIME
008A2808     3 - SIGMa
008A2808     1 - WAVeforms
-----------------------------------
008A282C     1 - NONE
-----------------------------------
008A283C     0 - CHAN1
008A283C     0 - CHANNEL1
008A283C     0 - ANAL1
008A283C     0 - ANALOG1
008A283C     1 - CHAN2
008A283C     1 - CHANNEL2
008A283C     1 - ANAL2
008A283C     1 - ANALOG2
008A283C     2 - CHAN3
008A283C     2 - CHANNEL3
008A283C     2 - ANAL3
008A283C     2 - ANALOG3
008A283C     3 - CHAN4
008A283C     3 - CHANNEL4
008A283C     3 - ANAL4
008A283C     3 - ANALOG4
008A283C     9 - DIG0
008A283C     9 - DIGITAL0
008A283C    10 - DIG1
008A283C    10 - DIGITAL1
008A283C    11 - DIG2
008A283C    11 - DIGITAL2
008A283C    12 - DIG3
008A283C    12 - DIGITAL3
008A283C    13 - DIG4
008A283C    13 - DIGITAL4
008A283C    14 - DIG5
008A283C    14 - DIGITAL5
008A283C    15 - DIG6
008A283C    15 - DIGITAL6
008A283C    16 - DIG7
008A283C    16 - DIGITAL7
008A283C    17 - DIG8
008A283C    17 - DIGITAL8
008A283C    18 - DIG9
008A283C    18 - DIGITAL9
008A283C    19 - DIG10
008A283C    19 - DIGITAL10
008A283C    20 - DIG11
008A283C    20 - DIGITAL11
008A283C    21 - DIG12
008A283C    21 - DIGITAL12
008A283C    22 - DIG13
008A283C    22 - DIGITAL13
008A283C    23 - DIG14
008A283C    23 - DIGITAL14
008A283C    24 - DIG15
008A283C    24 - DIGITAL15
008A283C    25 - FUNC
008A283C    25 - FUNCTION
008A283C    25 - FUNC1
008A283C    25 - FUNCTION1
008A283C    25 - MATH
008A283C    26 - FUNC2
008A283C    26 - FUNCTION2
008A283C    27 - FFT
008A283C    35 - WMEM1
008A283C    35 - WMEMORY1
008A283C    36 - WMEM2
008A283C    36 - WMEMORY2
008A283C    37 - WMEM3
008A283C    37 - WMEMORY3
008A283C    38 - WMEM4
008A283C    38 - WMEMORY4
008A283C     4 - EXTernal
008A283C     5 - EXTernal
008A283C 65535 - NONE
008A283C    41 - CYCLe
008A283C    42 - DISPlay
008A283C    43 - AUTO
-----------------------------------
008A29EC     0 - CHAN1
008A29EC     0 - CHANNEL1
008A29EC     0 - ANAL1
008A29EC     0 - ANALOG1
008A29EC     1 - CHAN2
008A29EC     1 - CHANNEL2
008A29EC     1 - ANAL2
008A29EC     1 - ANALOG2
008A29EC     2 - CHAN3
008A29EC     2 - CHANNEL3
008A29EC     2 - ANAL3
008A29EC     2 - ANALOG3
008A29EC     3 - CHAN4
008A29EC     3 - CHANNEL4
008A29EC     3 - ANAL4
008A29EC     3 - ANALOG4
008A29EC     9 - DIG0
008A29EC     9 - DIGITAL0
008A29EC    10 - DIG1
008A29EC    10 - DIGITAL1
008A29EC    11 - DIG2
008A29EC    11 - DIGITAL2
008A29EC    12 - DIG3
008A29EC    12 - DIGITAL3
008A29EC    13 - DIG4
008A29EC    13 - DIGITAL4
008A29EC    14 - DIG5
008A29EC    14 - DIGITAL5
008A29EC    15 - DIG6
008A29EC    15 - DIGITAL6
008A29EC    16 - DIG7
008A29EC    16 - DIGITAL7
008A29EC    17 - DIG8
008A29EC    17 - DIGITAL8
008A29EC    18 - DIG9
008A29EC    18 - DIGITAL9
008A29EC    19 - DIG10
008A29EC    19 - DIGITAL10
008A29EC    20 - DIG11
008A29EC    20 - DIGITAL11
008A29EC    21 - DIG12
008A29EC    21 - DIGITAL12
008A29EC    22 - DIG13
008A29EC    22 - DIGITAL13
008A29EC    23 - DIG14
008A29EC    23 - DIGITAL14
008A29EC    24 - DIG15
008A29EC    24 - DIGITAL15
008A29EC    25 - FUNC
008A29EC    25 - FUNCTION
008A29EC    25 - FUNC1
008A29EC    25 - FUNCTION1
008A29EC    25 - MATH
008A29EC    26 - FUNC2
008A29EC    26 - FUNCTION2
008A29EC    27 - FFT
008A29EC    35 - WMEM1
008A29EC    35 - WMEMORY1
008A29EC    36 - WMEM2
008A29EC    36 - WMEMORY2
008A29EC    37 - WMEM3
008A29EC    37 - WMEMORY3
008A29EC    38 - WMEM4
008A29EC    38 - WMEMORY4
008A29EC     4 - EXTernal
008A29EC     5 - EXTernal
008A29EC 65535 - NONE
008A29EC    44 - DC
008A29EC    45 - AC
008A29EC    41 - CYCLe
008A29EC    42 - DISPlay
008A29EC    43 - AUTO
-----------------------------------
008A2BCC     0 - DELay
008A2BCC     1 - THResholds
-----------------------------------
008A2BE4     0 - CHAN1
008A2BE4     0 - CHANNEL1
008A2BE4     0 - ANAL1
008A2BE4     0 - ANALOG1
008A2BE4     1 - CHAN2
008A2BE4     1 - CHANNEL2
008A2BE4     1 - ANAL2
008A2BE4     1 - ANALOG2
008A2BE4     2 - CHAN3
008A2BE4     2 - CHANNEL3
008A2BE4     2 - ANAL3
008A2BE4     2 - ANALOG3
008A2BE4     3 - CHAN4
008A2BE4     3 - CHANNEL4
008A2BE4     3 - ANAL4
008A2BE4     3 - ANALOG4
008A2BE4     9 - DIG0
008A2BE4     9 - DIGITAL0
008A2BE4    10 - DIG1
008A2BE4    10 - DIGITAL1
008A2BE4    11 - DIG2
008A2BE4    11 - DIGITAL2
008A2BE4    12 - DIG3
008A2BE4    12 - DIGITAL3
008A2BE4    13 - DIG4
008A2BE4    13 - DIGITAL4
008A2BE4    14 - DIG5
008A2BE4    14 - DIGITAL5
008A2BE4    15 - DIG6
008A2BE4    15 - DIGITAL6
008A2BE4    16 - DIG7
008A2BE4    16 - DIGITAL7
008A2BE4    17 - DIG8
008A2BE4    17 - DIGITAL8
008A2BE4    18 - DIG9
008A2BE4    18 - DIGITAL9
008A2BE4    19 - DIG10
008A2BE4    19 - DIGITAL10
008A2BE4    20 - DIG11
008A2BE4    20 - DIGITAL11
008A2BE4    21 - DIG12
008A2BE4    21 - DIGITAL12
008A2BE4    22 - DIG13
008A2BE4    22 - DIGITAL13
008A2BE4    23 - DIG14
008A2BE4    23 - DIGITAL14
008A2BE4    24 - DIG15
008A2BE4    24 - DIGITAL15
008A2BE4    25 - FUNC
008A2BE4    25 - FUNCTION
008A2BE4    25 - FUNC1
008A2BE4    25 - FUNCTION1
008A2BE4    25 - MATH
008A2BE4    26 - FUNC2
008A2BE4    26 - FUNCTION2
008A2BE4    27 - FFT
008A2BE4    35 - WMEM1
008A2BE4    35 - WMEMORY1
008A2BE4    36 - WMEM2
008A2BE4    36 - WMEMORY2
008A2BE4    37 - WMEM3
008A2BE4    37 - WMEMORY3
008A2BE4    38 - WMEM4
008A2BE4    38 - WMEMORY4
008A2BE4     4 - EXTernal
008A2BE4     5 - EXTernal
008A2BE4 65535 - NONE
-----------------------------------
008A2D84     0 - T1090
008A2D84     1 - T2080
008A2D84     2 - VOLTage
-----------------------------------
008A2DC8     7 - ON
008A2DC8     0 - CURRent
008A2DC8     5 - MEAN
008A2DC8     3 - MINimum
008A2DC8     4 - MAXimum
008A2DC8     6 - STDDev
008A2DC8     2 - COUNt
-----------------------------------
008A2E00     0 - MAIN
008A2E00     0 - ALL
008A2E00     1 - ZOOM
008A2E00     2 - AUTO
-----------------------------------
008A2E24     1 - INFinite
-----------------------------------
008A2E34     1 - BMP
008A2E34     2 - BMP8bit
008A2E34     3 - PNG
008A2E34     5 - COLor
008A2E34     5 - HIRes
008A2E34     6 - GRAYscale
008A2E34     6 - LORes
008A2E34     7 - PRIN0
008A2E34     7 - PRINTER0
008A2E34     7 - PARallel
008A2E34     8 - PRIN1
008A2E34     8 - PRINTER1
008A2E34    10 - NOFactors
008A2E34     9 - FACTors
-----------------------------------
008A2E94     0 - CHAN1
008A2E94     0 - CHANNEL1
008A2E94     0 - ANAL1
008A2E94     0 - ANALOG1
008A2E94     1 - CHAN2
008A2E94     1 - CHANNEL2
008A2E94     1 - ANAL2
008A2E94     1 - ANALOG2
008A2E94     2 - CHAN3
008A2E94     2 - CHANNEL3
008A2E94     2 - ANAL3
008A2E94     2 - ANALOG3
008A2E94     3 - CHAN4
008A2E94     3 - CHANNEL4
008A2E94     3 - ANAL4
008A2E94     3 - ANALOG4
008A2E94     9 - DIG0
008A2E94     9 - DIGITAL0
008A2E94    10 - DIG1
008A2E94    10 - DIGITAL1
008A2E94    11 - DIG2
008A2E94    11 - DIGITAL2
008A2E94    12 - DIG3
008A2E94    12 - DIGITAL3
008A2E94    13 - DIG4
008A2E94    13 - DIGITAL4
008A2E94    14 - DIG5
008A2E94    14 - DIGITAL5
008A2E94    15 - DIG6
008A2E94    15 - DIGITAL6
008A2E94    16 - DIG7
008A2E94    16 - DIGITAL7
008A2E94    17 - DIG8
008A2E94    17 - DIGITAL8
008A2E94    18 - DIG9
008A2E94    18 - DIGITAL9
008A2E94    19 - DIG10
008A2E94    19 - DIGITAL10
008A2E94    20 - DIG11
008A2E94    20 - DIGITAL11
008A2E94    21 - DIG12
008A2E94    21 - DIGITAL12
008A2E94    22 - DIG13
008A2E94    22 - DIGITAL13
008A2E94    23 - DIG14
008A2E94    23 - DIGITAL14
008A2E94    24 - DIG15
008A2E94    24 - DIGITAL15
008A2E94    41 - POD1
008A2E94    41 - LCHAN0_7
008A2E94    42 - POD2
008A2E94    42 - LCHAN8_15
008A2E94    53 - DISable
008A2E94    54 - ENABle
-----------------------------------
008A2FE4     1 - NORMal
008A2FE4     0 - CURRent
-----------------------------------
008A2FF8     1 - ALL
008A2FF8     0 - DISPlayed
-----------------------------------
008A300C     0 - INSTrument
008A300C     1 - BOARd
-----------------------------------
008A3050     0 - CHAN1
008A3050     0 - CHANNEL1
008A3050     0 - ANAL1
008A3050     0 - ANALOG1
008A3050     1 - CHAN2
008A3050     1 - CHANNEL2
008A3050     1 - ANAL2
008A3050     1 - ANALOG2
008A3050     2 - CHAN3
008A3050     2 - CHANNEL3
008A3050     2 - ANAL3
008A3050     2 - ANALOG3
008A3050     3 - CHAN4
008A3050     3 - CHANNEL4
008A3050     3 - ANAL4
008A3050     3 - ANALOG4
008A3050     9 - DIG0
008A3050     9 - DIGITAL0
008A3050    10 - DIG1
008A3050    10 - DIGITAL1
008A3050    11 - DIG2
008A3050    11 - DIGITAL2
008A3050    12 - DIG3
008A3050    12 - DIGITAL3
008A3050    13 - DIG4
008A3050    13 - DIGITAL4
008A3050    14 - DIG5
008A3050    14 - DIGITAL5
008A3050    15 - DIG6
008A3050    15 - DIGITAL6
008A3050    16 - DIG7
008A3050    16 - DIGITAL7
008A3050    17 - DIG8
008A3050    17 - DIGITAL8
008A3050    18 - DIG9
008A3050    18 - DIGITAL9
008A3050    19 - DIG10
008A3050    19 - DIGITAL10
008A3050    20 - DIG11
008A3050    20 - DIGITAL11
008A3050    21 - DIG12
008A3050    21 - DIGITAL12
008A3050    22 - DIG13
008A3050    22 - DIGITAL13
008A3050    23 - DIG14
008A3050    23 - DIGITAL14
008A3050    24 - DIG15
008A3050    24 - DIGITAL15
008A3050    25 - FUNC
008A3050    25 - FUNCTION
008A3050    25 - FUNC1
008A3050    25 - FUNCTION1
008A3050    25 - MATH
008A3050    26 - FUNC2
008A3050    26 - FUNCTION2
008A3050    27 - FFT
008A3050     4 - EXTernal
008A3050    29 - BUS1
008A3050    30 - BUS2
008A3050    39 - ABUS
008A3050    39 - ABUS1
008A3050    40 - ABUS2
008A3050    31 - SBUS1
008A3050    31 - SBUS
008A3050    32 - SBUS2
008A3050    41 - POD1
008A3050    41 - LCHAN0_7
008A3050    42 - POD2
008A3050    42 - LCHAN8_15
-----------------------------------
008A31FC     0 - CHAN1
008A31FC     0 - CHANNEL1
008A31FC     0 - ANAL1
008A31FC     0 - ANALOG1
008A31FC     1 - CHAN2
008A31FC     1 - CHANNEL2
008A31FC     1 - ANAL2
008A31FC     1 - ANALOG2
008A31FC     2 - CHAN3
008A31FC     2 - CHANNEL3
008A31FC     2 - ANAL3
008A31FC     2 - ANALOG3
008A31FC     3 - CHAN4
008A31FC     3 - CHANNEL4
008A31FC     3 - ANAL4
008A31FC     3 - ANALOG4
008A31FC     9 - DIG0
008A31FC     9 - DIGITAL0
008A31FC    10 - DIG1
008A31FC    10 - DIGITAL1
008A31FC    11 - DIG2
008A31FC    11 - DIGITAL2
008A31FC    12 - DIG3
008A31FC    12 - DIGITAL3
008A31FC    13 - DIG4
008A31FC    13 - DIGITAL4
008A31FC    14 - DIG5
008A31FC    14 - DIGITAL5
008A31FC    15 - DIG6
008A31FC    15 - DIGITAL6
008A31FC    16 - DIG7
008A31FC    16 - DIGITAL7
008A31FC    17 - DIG8
008A31FC    17 - DIGITAL8
008A31FC    18 - DIG9
008A31FC    18 - DIGITAL9
008A31FC    19 - DIG10
008A31FC    19 - DIGITAL10
008A31FC    20 - DIG11
008A31FC    20 - DIGITAL11
008A31FC    21 - DIG12
008A31FC    21 - DIGITAL12
008A31FC    22 - DIG13
008A31FC    22 - DIGITAL13
008A31FC    23 - DIG14
008A31FC    23 - DIGITAL14
008A31FC    24 - DIG15
008A31FC    24 - DIGITAL15
008A31FC    25 - FUNC
008A31FC    25 - FUNCTION
008A31FC    25 - FUNC1
008A31FC    25 - FUNCTION1
008A31FC    25 - MATH
008A31FC    26 - FUNC2
008A31FC    26 - FUNCTION2
008A31FC    27 - FFT
008A31FC     4 - EXTernal
008A31FC    41 - POD1
008A31FC    41 - LCHAN0_7
008A31FC    42 - POD2
008A31FC    42 - LCHAN8_15
008A31FC    29 - BUS1
008A31FC    30 - BUS2
008A31FC    39 - ABUS
008A31FC    39 - ABUS1
008A31FC    40 - ABUS2
008A31FC    31 - SBUS1
008A31FC    31 - SBUS
008A31FC    32 - SBUS2
008A31FC    35 - WMEM1
008A31FC    35 - WMEMORY1
008A31FC    36 - WMEM2
008A31FC    36 - WMEMORY2
008A31FC    37 - WMEM3
008A31FC    37 - WMEMORY3
008A31FC    38 - WMEM4
008A31FC    38 - WMEMORY4
-----------------------------------
008A33D8     1 - GRATicule
008A33D8     0 - SCReen
-----------------------------------
008A33F0     3 - TIFF
008A33F0     6 - BMP
008A33F0     6 - BMP24bit
008A33F0     5 - BMP8bit
008A33F0     7 - PNG
008A33F0 65535 - NONE
-----------------------------------
008A3420     8 - CSV
008A3420    12 - ASCiixy
008A3420    16 - BINary
008A3420 65535 - NONE
-----------------------------------
008A3444     1 - ALL
008A3444     0 - CURRent
-----------------------------------
008A345C     0 - COLor
008A345C     1 - GRAYscale
008A345C     4 - DYNamic
008A345C 65535 - NONE
-----------------------------------
008A3480     0 - CANH
008A3480     1 - CANL
008A3480     2 - RX
008A3480     3 - TX
008A3480     4 - DIFL
008A3480     4 - DIFFerential
008A3480     5 - DIFH
-----------------------------------
008A34B8     4 - SOF
008A34B8     5 - ERRor
008A34B8     2 - IDEither
008A34B8     1 - IDData
008A34B8     0 - IDRemote
008A34B8     3 - DATA
008A34B8     6 - ALLerrors
008A34B8     7 - ACKerror
008A34B8     8 - OVERload
-----------------------------------
008A34FC     0 - FRAMe
008A34FC     2 - ERRor
008A34FC     7 - EVENt
-----------------------------------
008A351C     0 - WAKeup
008A351C     1 - TSS
008A351C     2 - BSS
008A351C     3 - FES
008A351C     3 - DTS
-----------------------------------
008A3548     0 - ALL
008A3548     1 - STARtup
008A3548     2 - NULL
008A3548     3 - SYNC
008A3548     5 - NORMal
008A3548     6 - NSTArtup
008A3548     7 - NNULl
008A3548     8 - NSYNc
008A3548     2 - ERRor
-----------------------------------
008A358C     0 - ALL
008A358C     4 - HCRC
008A358C     5 - FCRC
-----------------------------------
008A35AC     0 - STARt
008A35AC     1 - STOP
008A35AC     6 - NACKnowledge
008A35AC    13 - ANACk
008A35AC     7 - RESTart
008A35AC    12 - READEprom
008A35AC     2 - READ7
008A35AC     2 - READ
008A35AC     3 - NOTR7
008A35AC     3 - NOTREAD7
008A35AC     3 - NOTRead
008A35AC    14 - R7D2
008A35AC    14 - R7DATA2
008A35AC     4 - WRIT7
008A35AC     4 - WRITE7
008A35AC     4 - WRITe
008A35AC     5 - NOTW7
008A35AC     5 - NOTWRITE7
008A35AC     5 - NOTWrite
008A35AC    15 - W7D2
008A35AC    15 - W7DATA2
008A35AC     8 - READ10
008A35AC     9 - NOTR10
008A35AC     9 - NOTREAD10
008A35AC    10 - WRIT10
008A35AC    10 - WRITE10
008A35AC    11 - NOTW10
008A35AC    11 - NOTWRITE10
-----------------------------------
008A3660     6 - LIN
008A3660     2 - RX
008A3660     3 - TX
-----------------------------------
008A3680     0 - SYNCbreak
008A3680     1 - ID
008A3680     2 - DATA
008A3680     4 - PARityerror
008A3680     5 - CSUMerror
-----------------------------------
008A36AC     0 - LIN13
008A36AC     1 - LIN20
-----------------------------------
008A36C4     1 - CHIPselect
008A36C4     0 - NCHipselect
008A36C4     0 - NOTC
008A36C4     3 - TIMeout
-----------------------------------
008A36E8     0 - MOSI
008A36E8     1 - MISO
-----------------------------------
008A36F4     1 - BINary
008A36F4     0 - HEX
008A36F4     2 - ASCii
008A36F4     3 - DECimal
-----------------------------------
008A3718     0 - NONE
008A3718     0 - OFF
008A3718     1 - IIC
008A3718     2 - SPI
008A3718     3 - CAN
008A3718     4 - LIN
008A3718     5 - FLEXray
008A3718     6 - UART
008A3718     7 - I2S
008A3718     8 - M1553
008A3718     9 - A429
-----------------------------------
008A3768     0 - BIT7
008A3768     1 - BIT8
-----------------------------------
008A3780     1 - LSBFirst
008A3780     0 - MSBFirst
-----------------------------------
008A3798     0 - A
008A3798     1 - B
-----------------------------------
008A37B0     0 - CHAN1
008A37B0     0 - CHANNEL1
008A37B0     0 - ANAL1
008A37B0     0 - ANALOG1
008A37B0     1 - CHAN2
008A37B0     1 - CHANNEL2
008A37B0     1 - ANAL2
008A37B0     1 - ANALOG2
008A37B0     2 - CHAN3
008A37B0     2 - CHANNEL3
008A37B0     2 - ANAL3
008A37B0     2 - ANALOG3
008A37B0     3 - CHAN4
008A37B0     3 - CHANNEL4
008A37B0     3 - ANAL4
008A37B0     3 - ANALOG4
008A37B0     9 - DIG0
008A37B0     9 - DIGITAL0
008A37B0    10 - DIG1
008A37B0    10 - DIGITAL1
008A37B0    11 - DIG2
008A37B0    11 - DIGITAL2
008A37B0    12 - DIG3
008A37B0    12 - DIGITAL3
008A37B0    13 - DIG4
008A37B0    13 - DIGITAL4
008A37B0    14 - DIG5
008A37B0    14 - DIGITAL5
008A37B0    15 - DIG6
008A37B0    15 - DIGITAL6
008A37B0    16 - DIG7
008A37B0    16 - DIGITAL7
008A37B0    17 - DIG8
008A37B0    17 - DIGITAL8
008A37B0    18 - DIG9
008A37B0    18 - DIGITAL9
008A37B0    19 - DIG10
008A37B0    19 - DIGITAL10
008A37B0    20 - DIG11
008A37B0    20 - DIGITAL11
008A37B0    21 - DIG12
008A37B0    21 - DIGITAL12
008A37B0    22 - DIG13
008A37B0    22 - DIGITAL13
008A37B0    23 - DIG14
008A37B0    23 - DIGITAL14
008A37B0    24 - DIG15
008A37B0    24 - DIGITAL15
008A37B0     4 - EXTernal
008A37B0     5 - EXTernal
-----------------------------------
008A38E8 65535 - OFF
-----------------------------------
008A38F4     2 - NONE
008A38F4     1 - ODD
008A38F4     0 - EVEN
-----------------------------------
008A3914     0 - LOW
008A3914     1 - HIGH
-----------------------------------
008A3920     0 - RSTArt
008A3920     1 - RSTOp
008A3920     2 - RDATa
008A3920     3 - RD1
008A3920     4 - RD0
008A3920     5 - RDX
008A3920     6 - TSTArt
008A3920     7 - TSTOp
008A3920     8 - TDATa
008A3920     9 - TD1
008A3920    10 - TD0
008A3920    11 - TDX
008A3920    12 - PARityerror
-----------------------------------
008A397C     0 - LESSthan
008A397C     1 - GREaterthan
008A397C     2 - EQUal
008A397C     3 - NOTequal
-----------------------------------
008A39A0     0 - OFF
-----------------------------------
008A39B4     0 - I2S
008A39B4     1 - LJ
008A39B4     2 - RJ
-----------------------------------
008A39D4     0 - LEFT
008A39D4     1 - RIGHt
-----------------------------------
008A39EC     0 - EQUal
008A39EC     1 - NOTequal
008A39EC     2 - LESSthan
008A39EC     3 - GREaterthan
008A39EC     4 - INRange
008A39EC     5 - OUTRange
008A39EC     6 - INCReasing
008A39EC     7 - DECReasing
-----------------------------------
008A3A28     0 - DSTArt
008A3A28     1 - DSTOp
008A3A28     2 - CSTArt
008A3A28     3 - CSTOp
008A3A28     7 - RTA
008A3A28     8 - RTA11
008A3A28     4 - PERRor
008A3A28     5 - SERRor
008A3A28     6 - MERRor
-----------------------------------
008A3A6C     0 - WSTArt
008A3A6C     1 - WSTOp
008A3A6C     2 - LABel
008A3A6C     4 - LBITs
008A3A6C     5 - PERRor
008A3A6C     6 - WERRor
008A3A6C     7 - GERRor
008A3A6C     8 - WGERrors
008A3A6C     9 - ALLerrors
008A3A6C     3 - LRANge
008A3A6C    10 - ABITs
008A3A6C    12 - AOBits
008A3A6C    11 - AZBits
-----------------------------------
008A3AC8     0 - LDSDi
008A3AC8     1 - LDSSm
008A3AC8     2 - LDATa
-----------------------------------
008A3AE8     0 - HIGH
008A3AE8     1 - LOW
008A3AE8     2 - USER
-----------------------------------
008A3B08     0 - A
008A3B08     1 - B
008A3B08     2 - DIFFerential
-----------------------------------
008A3B28     0 - OFF
008A3B28     5 - SER1
008A3B28     5 - SERIAL1
008A3B28     5 - SERial
008A3B28     6 - SER2
008A3B28     6 - SERIAL2
008A3B28     1 - EDGE
008A3B28     2 - GLITch
008A3B28     3 - TRANsition
008A3B28     4 - RUNT
-----------------------------------
008A3B70     0 - STANdard
008A3B70     1 - EXTended
-----------------------------------
008A3B88     5 - ERRor
008A3B88     2 - IDEither
008A3B88     1 - IDData
008A3B88     0 - IDRemote
008A3B88     3 - DATA
008A3B88     6 - ALLerrors
008A3B88     8 - OVERload
-----------------------------------
008A3BC0     1 - GREaterthan
008A3BC0     0 - LESSthan
008A3BC0     2 - EQUal
008A3BC0     3 - NOTequal
-----------------------------------
008A3BE4     1 - RIGHt
008A3BE4     2 - LEFT
008A3BE4     0 - EITHer
-----------------------------------
008A3C04     1 - ID
008A3C04     2 - DATA
008A3C04     3 - ERRor
-----------------------------------
008A3C24     0 - MOSI
008A3C24     1 - MISO
-----------------------------------
008A3C3C     6 - NACKnowledge
008A3C3C    13 - ANACk
008A3C3C     7 - RESTart
008A3C3C    12 - READEprom
008A3C3C     2 - READ7
008A3C3C     2 - READ
008A3C3C    14 - R7D2
008A3C3C    14 - R7DATA2
008A3C3C     4 - WRIT7
008A3C3C     4 - WRITE7
008A3C3C     4 - WRITe
008A3C3C    15 - W7D2
008A3C3C    15 - W7DATA2
-----------------------------------
008A3C98     0 - EQUal
008A3C98     1 - NOTequal
008A3C98     2 - LESSthan
008A3C98     3 - GREaterthan
008A3C98     4 - INRange
008A3C98     5 - OUTRange
-----------------------------------
008A3CC8     2 - RDATa
008A3CC8     3 - RD1
008A3CC8     4 - RD0
008A3CC8     5 - RDX
008A3CC8     8 - TDATa
008A3CC8     9 - TD1
008A3CC8    10 - TD0
008A3CC8    11 - TDX
008A3CC8    12 - PARityerror
008A3CC8    13 - AERRor
-----------------------------------
008A3D10     1 - BINary
008A3D10     0 - HEX
008A3D10     3 - DECimal
-----------------------------------
008A3D30     0 - DSTArt
008A3D30     2 - CSTArt
008A3D30     7 - RTA
008A3D30     8 - RTA11
008A3D30     4 - PERRor
008A3D30     5 - SERRor
008A3D30     6 - MERRor
-----------------------------------
008A3D68     0 - FRAMe
008A3D68     1 - CYCLe
008A3D68     2 - DATA
008A3D68     3 - HERRor
008A3D68     4 - FERRor
008A3D68     5 - AERRor
-----------------------------------
008A3D98     2 - LABel
008A3D98     4 - LBITs
008A3D98     5 - PERRor
008A3D98     6 - WERRor
008A3D98     7 - GERRor
008A3D98     8 - WGERrors
008A3D98     9 - ALLerrors
-----------------------------------
008A3E24     0 - LAN
008A3E24     1 - TRIGger
-----------------------------------
008A3E3C     1 - RANDom
-----------------------------------
008A3E4C     0 - MASK
008A3E4C     1 - MEASure
008A3E4C     2 - SEGMented
008A3E4C     3 - LISTer
008A3E4C     4 - POWer
008A3E4C     5 - OFF
-----------------------------------
008A3E7C     1 - ALLSine
008A3E7C     2 - DEMSine
008A3E7C     0 - NORMal
-----------------------------------
008A3E9C     0 - GROund
008A3E9C     1 - CENTer
-----------------------------------
008A3EB4     0 - USER
008A3EB4     1 - SERVice
008A3EB4     2 - FACTory
-----------------------------------
008A3ED4     0 - INITialize
008A3ED4     1 - 0.1V
008A3ED4     2 - 2V
008A3ED4     3 - 10V
008A3ED4     4 - COMPlete
008A3ED4     5 - FAILed
008A3ED4     6 - CANCeled
-----------------------------------
008A3F0C     0 - CREate
008A3F0C     1 - APPend
-----------------------------------
008A3F24     0 - FILE
008A3F24     1 - SCReen
008A3F24     2 - BOTH
-----------------------------------
008A3F44     1 - ALL
-----------------------------------
008A3F58     0 - LOCK
008A3F58     1 - UNLock
-----------------------------------
008A3F6C     0 - LEFT
008A3F6C     1 - CENTer
008A3F6C     2 - RIGHt
-----------------------------------
008A3F8C     0 - MAIN
008A3F8C     0 - NORMal
008A3F8C     1 - WINDow
008A3F8C     1 - DELayed
008A3F8C     2 - ROLL
008A3F8C     3 - XY
-----------------------------------
008A3FBC     2 - GREaterthan
008A3FBC     1 - LESSthan
008A3FBC     4 - INRange
008A3FBC     4 - RANGe
008A3FBC     5 - OUTRange
008A3FBC     3 - TIMeout
008A3FBC     0 - ENTered
-----------------------------------
008A3FF4     0 - NONE
008A3FF4     2 - GREaterthan
008A3FF4     1 - LESSthan
008A3FF4     3 - RANGe
008A3FF4     3 - INRange
-----------------------------------
008A4020     1 - PATT1
008A4020     1 - PATTERN1
008A4020     3 - EDGE1
008A4020     0 - NONE
-----------------------------------
008A4044     2 - PATT2
008A4044     2 - PATTERN2
008A4044     4 - EDGE2
008A4044     0 - NONE
008A4044     6 - NREFind
-----------------------------------
008A409C     1 - PATT1
008A409C     1 - PATTERN1
008A409C     2 - PATT2
008A409C     2 - PATTERN2
008A409C     3 - EDGE1
008A409C     4 - EDGE2
008A409C     5 - TIMer
008A409C     0 - NONE
-----------------------------------
008A40FC     0 - FIE1
008A40FC     0 - FIELD1
008A40FC     0 - F1
008A40FC     1 - FIE2
008A40FC     1 - FIELD2
008A40FC     1 - F2
008A40FC     2 - AFIelds
008A40FC     2 - ALLFields
008A40FC     2 - ALLFLDS
008A40FC     4 - ALINes
008A40FC     4 - ALLLines
008A40FC     9 - LINE
008A40FC     3 - VERTical
008A40FC     5 - LFI1
008A40FC     5 - LFIELD1
008A40FC     5 - LINEF1
008A40FC     5 - LINEFIELD1
008A40FC     6 - LFI2
008A40FC     6 - LFIELD2
008A40FC     6 - LINEF2
008A40FC     6 - LINEFIELD2
008A40FC     7 - LALTernate
008A40FC     7 - LINEAlt
008A40FC     8 - LVERtical
008A40FC     8 - LINEVert
-----------------------------------
008A41A0     0 - CHAN1
008A41A0     0 - CHANNEL1
008A41A0     0 - ANAL1
008A41A0     0 - ANALOG1
008A41A0     1 - CHAN2
008A41A0     1 - CHANNEL2
008A41A0     1 - ANAL2
008A41A0     1 - ANALOG2
008A41A0     2 - CHAN3
008A41A0     2 - CHANNEL3
008A41A0     2 - ANAL3
008A41A0     2 - ANALOG3
008A41A0     3 - CHAN4
008A41A0     3 - CHANNEL4
008A41A0     3 - ANAL4
008A41A0     3 - ANALOG4
-----------------------------------
008A420C     3 - GENeric
008A420C     0 - NTSC
008A420C     1 - PAL
008A420C     4 - PALM
008A420C     2 - SECam
008A420C     5 - P480L60HZ
008A420C     5 - P480
008A420C     6 - P567L50HZ
008A420C     6 - P567
008A420C     7 - P720L50HZ
008A420C     8 - P720L60HZ
008A420C     8 - P720
008A420C     9 - P1080L24HZ
008A420C     9 - P1080
008A420C    10 - P1080L25HZ
008A420C    11 - P1080L30HZ
008A420C    12 - P1080L50HZ
008A420C    13 - P1080L60HZ
008A420C    14 - I1080L50HZ
008A420C    14 - I1080
008A420C    15 - I1080L60HZ
-----------------------------------
008A4298     0 - HEX
008A4298     2 - ASCii
-----------------------------------
008A42B0     0 - SOP
008A42B0     1 - EOP
008A42B0     2 - RESet
008A42B0     3 - ENTersuspend
008A42B0     4 - EXITsuspend
-----------------------------------
008A42DC    11 - LOW
008A42DC    12 - FULL
-----------------------------------
008A42F4     1 - DC
008A42F4     2 - AC
008A42F4     3 - LFReject
008A42F4     3 - LF
008A42F4     4 - TV
-----------------------------------
008A4320     1 - POSitive
008A4320     1 - RISing
008A4320     0 - NEGative
008A4320     0 - FALLing
-----------------------------------
008A4344     1 - POSitive
008A4344     1 - RISing
008A4344     0 - NEGative
008A4344     0 - FALLing
008A4344     3 - EITHer
008A4344     3 - BOTH
008A4344     2 - ALTernate
-----------------------------------
008A437C     0 - NORMal
008A437C     1 - AUTO
008A437C     0 - TRIGgered
-----------------------------------
008A439C     0 - CHAN1
008A439C     0 - CHANNEL1
008A439C     0 - ANAL1
008A439C     0 - ANALOG1
008A439C     1 - CHAN2
008A439C     1 - CHANNEL2
008A439C     1 - ANAL2
008A439C     1 - ANALOG2
008A439C     2 - CHAN3
008A439C     2 - CHANNEL3
008A439C     2 - ANAL3
008A439C     2 - ANALOG3
008A439C     3 - CHAN4
008A439C     3 - CHANNEL4
008A439C     3 - ANAL4
008A439C     3 - ANALOG4
008A439C     9 - DIG0
008A439C     9 - DIGITAL0
008A439C    10 - DIG1
008A439C    10 - DIGITAL1
008A439C    11 - DIG2
008A439C    11 - DIGITAL2
008A439C    12 - DIG3
008A439C    12 - DIGITAL3
008A439C    13 - DIG4
008A439C    13 - DIGITAL4
008A439C    14 - DIG5
008A439C    14 - DIGITAL5
008A439C    15 - DIG6
008A439C    15 - DIGITAL6
008A439C    16 - DIG7
008A439C    16 - DIGITAL7
008A439C    17 - DIG8
008A439C    17 - DIGITAL8
008A439C    18 - DIG9
008A439C    18 - DIGITAL9
008A439C    19 - DIG10
008A439C    19 - DIGITAL10
008A439C    20 - DIG11
008A439C    20 - DIGITAL11
008A439C    21 - DIG12
008A439C    21 - DIGITAL12
008A439C    22 - DIG13
008A439C    22 - DIGITAL13
008A439C    23 - DIG14
008A439C    23 - DIGITAL14
008A439C    24 - DIG15
008A439C    24 - DIGITAL15
008A439C     4 - EXTernal
008A439C     5 - EXTernal
008A439C     6 - LINE
008A439C     7 - WGEN
008A439C     8 - WMOD
008A439C 65535 - NONE
-----------------------------------
008A44EC     0 - CHAN1
008A44EC     0 - CHANNEL1
008A44EC     0 - ANAL1
008A44EC     0 - ANALOG1
008A44EC     1 - CHAN2
008A44EC     1 - CHANNEL2
008A44EC     1 - ANAL2
008A44EC     1 - ANALOG2
008A44EC     2 - CHAN3
008A44EC     2 - CHANNEL3
008A44EC     2 - ANAL3
008A44EC     2 - ANALOG3
008A44EC     3 - CHAN4
008A44EC     3 - CHANNEL4
008A44EC     3 - ANAL4
008A44EC     3 - ANALOG4
008A44EC     9 - DIG0
008A44EC     9 - DIGITAL0
008A44EC    10 - DIG1
008A44EC    10 - DIGITAL1
008A44EC    11 - DIG2
008A44EC    11 - DIGITAL2
008A44EC    12 - DIG3
008A44EC    12 - DIGITAL3
008A44EC    13 - DIG4
008A44EC    13 - DIGITAL4
008A44EC    14 - DIG5
008A44EC    14 - DIGITAL5
008A44EC    15 - DIG6
008A44EC    15 - DIGITAL6
008A44EC    16 - DIG7
008A44EC    16 - DIGITAL7
008A44EC    17 - DIG8
008A44EC    17 - DIGITAL8
008A44EC    18 - DIG9
008A44EC    18 - DIGITAL9
008A44EC    19 - DIG10
008A44EC    19 - DIGITAL10
008A44EC    20 - DIG11
008A44EC    20 - DIGITAL11
008A44EC    21 - DIG12
008A44EC    21 - DIGITAL12
008A44EC    22 - DIG13
008A44EC    22 - DIGITAL13
008A44EC    23 - DIG14
008A44EC    23 - DIGITAL14
008A44EC    24 - DIG15
008A44EC    24 - DIGITAL15
008A44EC     4 - EXTernal
008A44EC     5 - EXTernal
008A44EC     6 - LINE
008A44EC 65535 - NONE
008A44EC    42 - CMOS
008A44EC    43 - ECL
008A44EC    41 - TTL
-----------------------------------
008A4644     0 - NONE
008A4644     1 - EDGE
008A4644     2 - GLITch
008A4644     3 - PATTern
008A4644     4 - TV
008A4644     5 - EBURst
008A4644     6 - TRANsition
008A4644     7 - RUNT
008A4644     8 - SHOLd
008A4644     9 - SEQuence
008A4644    10 - NONE
008A4644    11 - USB
008A4644    16 - OR
008A4644    17 - DELay
008A4644    12 - SBUS1
008A4644    13 - SBUS2
008A4644    14 - SBUS3
008A4644    15 - SBUS4
008A4644    18 - AUTO
-----------------------------------
008A46C4     0 - OFF
008A46C4     1 - LFReject
008A46C4     1 - LF
008A46C4     2 - HFReject
008A46C4     2 - HF
-----------------------------------
008A46F0     0 - CHAN1
008A46F0     0 - CHANNEL1
008A46F0     0 - ANAL1
008A46F0     0 - ANALOG1
008A46F0     1 - CHAN2
008A46F0     1 - CHANNEL2
008A46F0     1 - ANAL2
008A46F0     1 - ANALOG2
008A46F0     2 - CHAN3
008A46F0     2 - CHANNEL3
008A46F0     2 - ANAL3
008A46F0     2 - ANALOG3
008A46F0     3 - CHAN4
008A46F0     3 - CHANNEL4
008A46F0     3 - ANAL4
008A46F0     3 - ANALOG4
008A46F0     9 - DIG0
008A46F0     9 - DIGITAL0
008A46F0    10 - DIG1
008A46F0    10 - DIGITAL1
008A46F0    11 - DIG2
008A46F0    11 - DIGITAL2
008A46F0    12 - DIG3
008A46F0    12 - DIGITAL3
008A46F0    13 - DIG4
008A46F0    13 - DIGITAL4
008A46F0    14 - DIG5
008A46F0    14 - DIGITAL5
008A46F0    15 - DIG6
008A46F0    15 - DIGITAL6
008A46F0    16 - DIG7
008A46F0    16 - DIGITAL7
008A46F0    17 - DIG8
008A46F0    17 - DIGITAL8
008A46F0    18 - DIG9
008A46F0    18 - DIGITAL9
008A46F0    19 - DIG10
008A46F0    19 - DIGITAL10
008A46F0    20 - DIG11
008A46F0    20 - DIGITAL11
008A46F0    21 - DIG12
008A46F0    21 - DIGITAL12
008A46F0    22 - DIG13
008A46F0    22 - DIGITAL13
008A46F0    23 - DIG14
008A46F0    23 - DIGITAL14
008A46F0    24 - DIG15
008A46F0    24 - DIGITAL15
008A46F0     4 - EXTernal
008A46F0     5 - EXTernal
008A46F0 65535 - NONE
-----------------------------------
008A4854     0 - CHAN1
008A4854     0 - CHANNEL1
008A4854     0 - ANAL1
008A4854     0 - ANALOG1
008A4854     1 - CHAN2
008A4854     1 - CHANNEL2
008A4854     1 - ANAL2
008A4854     1 - ANALOG2
008A4854     2 - CHAN3
008A4854     2 - CHANNEL3
008A4854     2 - ANAL3
008A4854     2 - ANALOG3
008A4854     3 - CHAN4
008A4854     3 - CHANNEL4
008A4854     3 - ANAL4
008A4854     3 - ANALOG4
008A4854    41 - POD1
008A4854    41 - LCHAN0_7
008A4854    42 - POD2
008A4854    42 - LCHAN8_15
008A4854 65535 - NONE
-----------------------------------
008A48E0     0 - BYTE
008A48E0     1 - WORD
008A48E0     4 - ASCii
008A48E0     5 - ASCii
-----------------------------------
008A4904     0 - MAIN
008A4904     0 - NORMal
-----------------------------------
008A491C     1 - MSBFirst
008A491C     0 - LSBFirst
-----------------------------------
008A4924     0 - NORMal
008A4924     1 - MAXimum
008A4924     1 - ALL
008A4924     2 - RAW
-----------------------------------
008A4948     0 - CHAN1
008A4948     0 - CHANNEL1
008A4948     0 - ANAL1
008A4948     0 - ANALOG1
008A4948     1 - CHAN2
008A4948     1 - CHANNEL2
008A4948     1 - ANAL2
008A4948     1 - ANALOG2
008A4948     2 - CHAN3
008A4948     2 - CHANNEL3
008A4948     2 - ANAL3
008A4948     2 - ANALOG3
008A4948     3 - CHAN4
008A4948     3 - CHANNEL4
008A4948     3 - ANAL4
008A4948     3 - ANALOG4
008A4948    25 - FUNC
008A4948    25 - FUNCTION
008A4948    25 - FUNC1
008A4948    25 - FUNCTION1
008A4948    25 - MATH
008A4948    26 - FUNC2
008A4948    26 - FUNCTION2
008A4948    27 - FFT
008A4948    35 - WMEM1
008A4948    35 - WMEMORY1
008A4948    36 - WMEM2
008A4948    36 - WMEMORY2
008A4948    37 - WMEM3
008A4948    37 - WMEMORY3
008A4948    38 - WMEM4
008A4948    38 - WMEMORY4
008A4948     4 - EXTernal
008A4948    29 - BUS1
008A4948    30 - BUS2
008A4948    39 - ABUS
008A4948    39 - ABUS1
008A4948    40 - ABUS2
008A4948    31 - SBUS1
008A4948    31 - SBUS
008A4948    32 - SBUS2
008A4948     9 - POD1
008A4948    17 - POD2
-----------------------------------
008A4A58     0 - SUB0
008A4A58     1 - SUB1
008A4A58     0 - RX
008A4A58     1 - TX
008A4A58     0 - MOSI
008A4A58     1 - MISO
-----------------------------------
008A4A88     0 - SINusoid
008A4A88     1 - NOISy
008A4A88     2 - PHASe
008A4A88    18 - HARMonics
008A4A88    17 - COUPling
008A4A88     3 - RINGing
008A4A88     4 - SINGle
008A4A88     5 - AM
008A4A88     6 - CLK
008A4A88     7 - GLITch
008A4A88    15 - BURSt
008A4A88     8 - MSO
008A4A88     9 - RUNT
008A4A88    10 - TRANsition
008A4A88    11 - RFBurst
008A4A88    12 - FMBurst
008A4A88    13 - SHOLd
008A4A88    14 - LFSine
008A4A88    16 - ETE
008A4A88    19 - CAN
008A4A88    21 - LIN
008A4A88    23 - UART
008A4A88    24 - I2C
008A4A88    25 - SPI
008A4A88    26 - I2S
008A4A88    20 - ARINc
008A4A88    22 - CANLin
008A4A88    27 - FLEXray
008A4A88    28 - MIL
008A4A88    29 - MIL2
-----------------------------------
008A4B48     0 - SINusoid
008A4B48     1 - SQUare
008A4B48     2 - RAMP
008A4B48     3 - PULSe
008A4B48     4 - DC
008A4B48     5 - NOISe
008A4B48     6 - SINC
008A4B48     7 - EXPRise
008A4B48     8 - EXPFall
008A4B48     9 - CARDiac
008A4B48    10 - GAUSsian
008A4B48    11 - ARBitrary
-----------------------------------
008A4B9C     0 - ONEMeg
008A4B9C     1 - FIFTy
-----------------------------------
008A4BB4     1 - MSBFirst
008A4BB4     0 - LSBFirst
-----------------------------------
008A4BCC     0 - AM
008A4BCC     1 - FM
008A4BCC     2 - FSK
-----------------------------------
008A4BEC     0 - NORMal
008A4BEC     1 - INVerted
-----------------------------------
008A4C04     0 - CHAN1
008A4C04     0 - CHANNEL1
008A4C04     0 - ANAL1
008A4C04     0 - ANALOG1
008A4C04     1 - CHAN2
008A4C04     1 - CHANNEL2
008A4C04     1 - ANAL2
008A4C04     1 - ANALOG2
008A4C04     2 - CHAN3
008A4C04     2 - CHANNEL3
008A4C04     2 - ANAL3
008A4C04     2 - ANALOG3
008A4C04     3 - CHAN4
008A4C04     3 - CHANNEL4
008A4C04     3 - ANAL4
008A4C04     3 - ANALOG4
008A4C04    35 - WMEM1
008A4C04    35 - WMEMORY1
008A4C04    36 - WMEM2
008A4C04    36 - WMEMORY2
008A4C04    37 - WMEM3
008A4C04    37 - WMEMORY3
008A4C04    38 - WMEM4
008A4C04    38 - WMEMORY4
008A4C04    25 - FUNC
008A4C04    25 - FUNCTION
008A4C04    25 - FUNC1
008A4C04    25 - FUNCTION1
008A4C04    25 - MATH
008A4C04    26 - FUNC2
008A4C04    26 - FUNCTION2
008A4C04    27 - FFT
008A4C04 65535 - NONE
-----------------------------------
008A4CD8     0 - CHAN1
008A4CD8     0 - CHANNEL1
008A4CD8     0 - ANAL1
008A4CD8     0 - ANALOG1
008A4CD8     1 - CHAN2
008A4CD8     1 - CHANNEL2
008A4CD8     1 - ANAL2
008A4CD8     1 - ANALOG2
008A4CD8     2 - CHAN3
008A4CD8     2 - CHANNEL3
008A4CD8     2 - ANAL3
008A4CD8     2 - ANALOG3
008A4CD8     3 - CHAN4
008A4CD8     3 - CHANNEL4
008A4CD8     3 - ANAL4
008A4CD8     3 - ANALOG4
008A4CD8    25 - FUNC
008A4CD8    25 - FUNCTION
008A4CD8    25 - FUNC1
008A4CD8    25 - FUNCTION1
008A4CD8    25 - MATH
008A4CD8    26 - FUNC2
008A4CD8    26 - FUNCTION2
008A4CD8    27 - FFT
008A4CD8    35 - WMEM1
008A4CD8    35 - WMEMORY1
008A4CD8    36 - WMEM2
008A4CD8    36 - WMEMORY2
008A4CD8    37 - WMEM3
008A4CD8    37 - WMEMORY3
008A4CD8    38 - WMEM4
008A4CD8    38 - WMEMORY4
008A4CD8 65535 - NONE
-----------------------------------
008A4DAC     0 - CHAN1
008A4DAC     0 - CHANNEL1
008A4DAC     0 - ANAL1
008A4DAC     0 - ANALOG1
008A4DAC     1 - CHAN2
008A4DAC     1 - CHANNEL2
008A4DAC     1 - ANAL2
008A4DAC     1 - ANALOG2
008A4DAC     2 - CHAN3
008A4DAC     2 - CHANNEL3
008A4DAC     2 - ANAL3
008A4DAC     2 - ANALOG3
008A4DAC     3 - CHAN4
008A4DAC     3 - CHANNEL4
008A4DAC     3 - ANAL4
008A4DAC     3 - ANALOG4
008A4DAC 65535 - NONE
-----------------------------------
008A4E20     0 - HARMonics
008A4E20     1 - EFFiciency
008A4E20     4 - RIPPle
008A4E20     5 - MODulation
008A4E20     6 - QUALity
008A4E20     8 - SLEW
008A4E20    10 - SWITch
008A4E20     3 - INRush
008A4E20    11 - TRANsient
008A4E20    12 - ONOFf
008A4E20     7 - PSRR
-----------------------------------
008A4E70     0 - F50
008A4E70     1 - F60
008A4E70     2 - F400
-----------------------------------
008A4E90     0 - A
008A4E90     1 - B
008A4E90     2 - C
008A4E90     3 - D
-----------------------------------
008A4EB4     2 - TABLe
008A4EB4     1 - BAR
008A4EB4     0 - OFF
-----------------------------------
008A4EF4     0 - V
008A4EF4     1 - I
-----------------------------------
008A4F0C     1 - PERiod
008A4F0C     0 - FREQuency
008A4F0C     2 - PWIDth
008A4F0C     3 - NWIDth
008A4F0C     5 - DUTYcycle
008A4F0C    42 - VRATio
008A4F0C    20 - VAVerage
008A4F0C    29 - ACRMs
008A4F0C    30 - RISetime
008A4F0C    31 - FALLtime
-----------------------------------
008A4F54    50 - FACTor
008A4F54    51 - REAL
008A4F54    52 - APParent
008A4F54    53 - REACtive
008A4F54    54 - CRESt
008A4F54    55 - ANGLe
-----------------------------------
008A4F84     0 - WAVeform
008A4F84     1 - RDS
008A4F84     2 - VCE
-----------------------------------
008A4FA4     0 - DCDC
008A4FA4     1 - DCAC
008A4FA4     2 - ACDC
008A4FA4     3 - ACAC
-----------------------------------
008A4FC8     0 - CH1
008A4FC8     1 - CH2
008A4FC8     2 - CH3
008A4FC8     3 - CH4
008A4FC8    35 - REF1
008A4FC8    36 - REF2
008A4FC8    37 - REF3
008A4FC8    38 - REF4
008A4FC8    25 - MATH
008A4FC8    25 - MATH1
008A4FC8    25 - MATH2
008A4FC8    25 - MATH3
-----------------------------------
008A501C     1 - ENGLish
008A501C     3 - FRENch
008A501C     2 - GERMan
008A501C     5 - ITALian
008A501C    10 - PORTUguese
008A501C     4 - SPANish
008A501C    11 - RUSSian
008A501C     7 - JAPAnese
008A501C     8 - KOREan
008A501C     9 - TRADitionalchinese
008A501C     6 - SIMPlifiedchinese
-----------------------------------
008A506C     0 - INFInite
-----------------------------------
008A5080     0 - SAMple
008A5080     1 - PEAKdetect
008A5080     2 - AVErage
008A5080     3 - ENVelope
008A5080     4 - OTHER
-----------------------------------
008A50AC     1 - RUNSTop
008A50AC     2 - SEQuence
-----------------------------------
008A50C4     0 - OFF
008A50C4     0 - STOP
008A50C4     1 - ON
008A50C4     1 - RUN
-----------------------------------
008A50E8     0 - EXECute
008A50E8     1 - UNDO
008A50E8     2 - VIDeo
008A50E8     3 - VFields
008A50E8     4 - VLines
-----------------------------------
008A5114     0 - LOW
008A5114     1 - HIGH
-----------------------------------
008A512C     0 - FORWards
008A512C     1 - BACKWards
-----------------------------------
008A5140     1 - RISe
008A5140     0 - FALL
-----------------------------------
008A5158    15 - AMPlitude
008A5158    22 - AREa
008A5158    47 - BURst
008A5158    21 - CARea
008A5158    18 - CMEan
008A5158    24 - CRMs
008A5158    38 - DELay
008A5158    31 - FALL
008A5158     0 - FREQuency
008A5158    12 - HIGH
008A5158    13 - LOW
008A5158    11 - MAXimum
008A5158    19 - MEAN
008A5158    14 - MINI
008A5158    14 - MINimum
008A5158     6 - NDUty
008A5158    33 - NOVershoot
008A5158     3 - NWIdth
008A5158     5 - PDUT
008A5158     5 - PDUty
008A5158     1 - PERIod
008A5158    39 - PHAse
008A5158    16 - PK2pk
008A5158    32 - POVershoot
008A5158     2 - PWIdth
008A5158    30 - RISe
008A5158    25 - RMS
-----------------------------------
008A5208     0 - ABSolute
008A5208     1 - PERCent
-----------------------------------
008A521C     0 - OFF
008A521C     1 - MEAS1
008A521C     2 - MEAS2
008A521C     3 - MEAS3
008A521C     4 - MEAS4
-----------------------------------
008A5248     0 - INFiniivision
008A5248     1 - TDS3K
008A5248     0 - STANdard
-----------------------------------
008A5268     0 - AC
008A5268     1 - DC
008A5268     2 - HFRej
008A5268     3 - LFRej
008A5268     4 - NOISErej
-----------------------------------
008A5294     1 - RISe
008A5294     0 - FALL
008A5294     4 - OTHER
-----------------------------------
008A52B4     0 - CH1
008A52B4     1 - CH2
008A52B4     2 - CH3
008A52B4     3 - CH4
008A52B4     5 - EXT
008A52B4     6 - EXT10
008A52B4     7 - VERTical
008A52B4     4 - LINE
008A52B4     8 - ALTernating
008A52B4     9 - OTHER
-----------------------------------
008A52FC     0 - ECL
008A52FC     1 - TTL
-----------------------------------
008A5314     1 - AUTO
008A5314     0 - NORMal
-----------------------------------
008A532C     0 - EDGe
008A532C     1 - VIDeo
008A532C     2 - COMMunication
008A532C     3 - LOGIc
008A532C     4 - PULse
008A532C     5 - OTHER
-----------------------------------
008A535C     0 - WIDth
008A535C     1 - RUNT
008A535C     2 - SLEWRate
-----------------------------------
008A537C     3 - EITher
008A537C     1 - POSITIVe
008A537C     0 - NEGAtive
-----------------------------------
008A539C     0 - TTL
008A539C     1 - ECL
-----------------------------------
008A53B4     0 - OCCurs
008A53B4     1 - TRUe
008A53B4     2 - FALSe
008A53B4     3 - LESSThan
008A53B4     4 - MOREThan
008A53B4     5 - EQual
008A53B4     6 - NOTEQual
008A53B4     7 - OTHER
-----------------------------------
008A53F0     3 - SLOWERthan
008A53F0     4 - FASTERThan
008A53F0     5 - EQual
008A53F0     6 - NOTEQual
008A53F0     7 - OTHER
-----------------------------------
008A541C     0 - HD1080I50
008A541C     1 - HD1080I60
008A541C     2 - HD1080P24
008A541C     3 - HD1080P25
008A541C     4 - HD1080SF24
008A541C     5 - HD480P60
008A541C     6 - HD720P60
008A541C     7 - OTHER
-----------------------------------
008A5458     0 - NTSc
008A5458     1 - PAL
008A5458     2 - SECAM
008A5458     3 - CUSTom
008A5458     4 - HDTV
008A5458     5 - OTHER
-----------------------------------
008A5488     0 - ODD
008A5488     1 - EVEN
008A5488     2 - ALLFields
008A5488     4 - ALLLines
008A5488     0 - FIELD1
008A5488     1 - FIELD2
008A5488     9 - NUMERic
008A5488    10 - OTHER
-----------------------------------
008A54C4     0 - AND
008A54C4     1 - NANd
008A54C4     2 - NOR
008A54C4     3 - OR
008A54C4     4 - OTHER
-----------------------------------
008A54F0     1 - PATtern
008A54F0     0 - STATE
-----------------------------------
008A5508     1 - HIGH
008A5508     0 - LOW
008A5508     6 - OTHER
-----------------------------------
008A5528    20 - TWEnty
008A5528   100 - HUNdred
008A5528   150 - ONEFifty
008A5528   500 - FULl
008A5528    20 - ON
008A5528   500 - OFF
-----------------------------------
008A5558     2 - AC
008A5558     1 - DC
008A5558     0 - GND
-----------------------------------
008A5578    12 - A
008A5578     1 - V
-----------------------------------
008A5590     0 - FIFty
008A5590     1 - MEG
-----------------------------------
008A55A8     3 - BLAckmanharris
008A55A8     1 - HAMming
008A55A8     2 - HANning
008A55A8     0 - RECTangular
008A55A8     4 - OTHER
-----------------------------------
008A55D4     0 - ADVanced
008A55D4     1 - DPO
008A55D4     2 - DUAL
008A55D4     3 - FFT
008A55D4     4 - OTHER
-----------------------------------
008A5600     0 - DB
008A5600     1 - LINEAR
-----------------------------------
008A5618     0 - RI
008A5618     1 - RP
-----------------------------------
008A5630     1 - MSB
008A5630     0 - LSB
-----------------------------------
008A5648     4 - ASCII
008A5648     6 - BIN
-----------------------------------
008A5660     3 - ENV
008A5660     0 - Y
-----------------------------------
008A5678     0 - ASCIi
008A5678     1 - RIBinary
008A5678     2 - RPBinary
008A5678     3 - SRIbinary
008A5678     4 - SRPbinary
-----------------------------------
008A56A4     0 - OFF
008A56A4     1 - HBArs
008A56A4     2 - WAVEform
008A56A4     3 - VBArs
008A56A4     4 - GRATicule
008A56A4     5 - OTHER
-----------------------------------
008A56D4     3 - CURSOR1
008A56D4     4 - CURSOR2
-----------------------------------
008A56EC     0 - TRACk
008A56EC     1 - INDependent
-----------------------------------
008A5704     0 - HIGH
008A5704     1 - MEDium
008A5704     2 - LOW
-----------------------------------
008A5724     1 - INFInite
008A5724     0 - AUTO
008A5724     0 - MINImum
-----------------------------------
```