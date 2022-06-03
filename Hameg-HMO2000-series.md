## Known issues

### One sample wide SCPI and display data glitches

 * __Symptom:__ "*The data I get from the SCPI interface is not the same as the data on the display! There are glitches at (some) falling edges.*" / *The error is always exactly one sample wide*
 * __Hypothesis:__ Firmware [off-by-one error](https://en.wikipedia.org/wiki/Off-by-one_error).
 * __Resolution:__ Hameg was acquired and the devices are now no longer supported, so software workarounds are necessary. See [this solution](https://www.eevblog.com/forum/testgear/hmo2024-glitches-in-scpi-data/msg3496888/#msg3496888).
 * __Affected devices:__
   * HMO2008 (display data affected)
   * HMO2024 (SCPI data affected)