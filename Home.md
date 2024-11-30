Welcome to the **[lxi-tools](https://github.com/lxi-tools/lxi-tools/)** wiki!

## Supported devices

Any LXI certified or compatible device *should* work with **lxi-tools**. For reports of successfully tested devices, please refer to the [tested instruments list](https://github.com/lxi-tools/lxi-tools/#5-tested-instruments). 

## Background information

[LXI](https://en.wikipedia.org/wiki/LAN_eXtensions_for_Instrumentation) is a standard for the programming of test instruments across [ethernet](https://en.wikipedia.org/wiki/Ethernet).

In practice, this consists of device discovery, querying and programming.

In **lxi-tools** discovery occurs via [liblxi](https://github.com/lxi-tools/liblxi) which can use either [MDNS](https://en.wikipedia.org/wiki/Multicast_DNS) (preferred and faster method; [reference implementation](https://www.lxistandard.org/Resources/LXIDiscoveryTool.aspx); in the market since 2008) or the older [VXI-11](http://www.vxibus.org/specifications.html) (2000) protocol.

Querying and programming occur over various carrier protocols (such as raw [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol), [VXI-11](http://www.vxibus.org/specifications.html) (including vendor-specific "derivatives" like RSIB) or &mdash; rarely used and [not yet supported](https://github.com/lxi-tools/libhislip) &mdash; [HiSLIP](https://en.wikipedia.org/wiki/High_Speed_LAN_Instrument_Protocol)) that encapsulate [SCPI](https://en.wikipedia.org/wiki/Standard_Commands_for_Programmable_Instruments), a relatively ill-defined family of simple text-based protocols with very poor standardization across vendors (see [SCPI-1999 specification](https://www.ivifoundation.org/docs/scpi-99.pdf)). Areas where vendors tend to differ include fundamental areas such as channel specification, device modes and channel states.

Note that while SCPI was historically often used across alternate (non-ethernet) interfaces, such as [IEEE-488](https://en.wikipedia.org/wiki/IEEE-488).1 (GPIB), [RS-232](https://en.wikipedia.org/wiki/RS-232), [RS-422](https://en.wikipedia.org/wiki/RS-422), and [USB](https://en.wikipedia.org/wiki/Universal_Serial_Bus), lxi-tools only supports LXI communication which by definition occurs via ethernet. Ethernet is superior to the alternate buses in that it provides higher signal integrity, supports longer cable runs, is cheaper, is ubiquitous, and LXI being based upon [TCP/IP](https://en.wikipedia.org/wiki/Internet_protocol_suite) supports global routing so your instruments can be located in other rooms, buildings, cities or countries.

## Additional instrument information

Organised by manufacturer and product series.

### Fluke
 * [8840A series](https://github.com/lxi-tools/lxi-tools/wiki/Fluke-8840A-series)

### Hameg

 * [HMO2000 series](https://github.com/lxi-tools/lxi-tools/wiki/Hameg-HMO2000-series)

### Hantek

 * [Hantek DSO4000 series](https://github.com/lxi-tools/lxi-tools/wiki/Hantek-DSO4000-series)

### Keysight

Note: [Keysight have a terrible record of refusing to support their equipment](https://www.eevblog.com/forum/testgear/keysight-officially-lost-the-plot-dont-buy-if-youre-a-hobbyist/).

 * [DSOX1200A-G series](https://github.com/lxi-tools/lxi-tools/wiki/Keysight-DSOX1200A-G-series)
 * [InfiniiVision 1000 X series](https://github.com/lxi-tools/lxi-tools/wiki/Keysight-InfiniiVision-1000-X-series)
 * [InfiniiVision 3000T X series](https://github.com/lxi-tools/lxi-tools/wiki/Keysight-InfiniiVision-3000T-X-series)
 * [InfiniiVision 4000 X series](https://github.com/lxi-tools/lxi-tools/wiki/Keysight-InfiniiVision-4000-X-series)
 * [N15000 series](https://github.com/lxi-tools/lxi-tools/wiki/Keysight-N15000-series)

### Rigol

 * [DG800 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DG800-series)
 * [DG1000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DG1000-series)
 * [DG4000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DG4000-series)
 * [DG5000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DG5000-series)
 * [DL3000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DL3000-series)
 * [DM3058 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DM3058-series)
 * [DM3068 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DM3068-series)
 * [DP800 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DP800-series)
 * [DS1000Z series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DS1000Z-series)
 * [DS2000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DS2000-series)
 * [DS4000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DS4000-series)
 * [DS6000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DS6000-series)
 * [DS7000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DS7000-series)
 * [DSA800 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DSA800-series)
 * [DSA1000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DSA1000-series)
 * [DSG800 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DSG800-series)
 * [DSG3000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-DSG3000-series)
 * [MSO5000 series](https://github.com/lxi-tools/lxi-tools/wiki/Rigol-MSO5000-series)

### Rohde & Schwarz

 * [Rohde & Schwarz SCPI programming manuals](https://www.rohde-schwarz.com/us/manual/remote-control-via-scpi-manuals-gb1_78701-1090624.html)

### Siglent

 * [SDG5000 series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SDG5000-series)
 * [SDM3045X series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SDM3045X-series)
 * [SDM3055-SC series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SDM-3055-SC)
 * [SDS1000CML-CNL series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SDS1000CML-CNL-series)
 * [SDS2000X series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SDS2000X-series)
 * [SHS800 series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SHS800-series)
 * [SPD3303X series](https://github.com/lxi-tools/lxi-tools/wiki/Siglent-SPD3303X-series)

### Undocumented, old or unsupported instruments

If you cannot find documentation on an instrument, you could try the following:
 * **Obtain a vendor driver or driver-shim**. For example, IVI appears to be some sort of thin windows library API to SCPI translation layer and there is a [list of official IVI drivers](https://www.ivifoundation.org/registered_drivers/driver_registry.aspx) that may provide clues as to how to obtain commercial driver software for those instruments.
   * **Analyse windows driver software directly** (for example using `strings`, a dissassembly or resource extraction tool such as `dumpbin /SECTION:.text /DISASM target.dll > strings.txt`, or a [disassembler](https://en.wikipedia.org/wiki/Disassembler))
   * **Capture communication between the instrument and commercial driver GUIs or IVI drivers** using a tool like [Wireshark](https://www.wireshark.org/) or [tcpdump](https://github.com/the-tcpdump-group/tcpdump)
 * **Analyse device firmware directly**, for example using [binwalk](https://github.com/ReFirmLabs/binwalk)
   * Most vendors provide firmware downloads from their websites
   * If you have an old or unsupported device, you can [attempt to extract the firmware directly](https://embeddedbits.org/2020-02-20-extracting-firmware-from-devices-using-jtag/)
 * **Analyze similar devices** and look for similar command patterns

Should you have success breathing life in to undocumented, old or unsupported instruments, please consider sharing your knowledge in this wiki.

### Pre-LXI equipment

 * If you are interested in capturing screenshots from older gear that doesn't support LXI, check out [making screenshots of test equipment old and new](https://tomverbeure.github.io/2024/11/29/Making-Screenshots-of-Test-Equipment.html).