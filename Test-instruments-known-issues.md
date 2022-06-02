## Rigol

### DS1074Z+ (and possibly others)

#### LXI timeouts

 * **Symptom:** LXI connects but fails to function as expected, generating errors and timeouts. Cryptic errors may be displayed on the scope screen.
 * **Solution:** Unplug the USB cable and restart the scope.
 * **Hypothesis:** System firmware supports either USB or LAN based remote control, not both simultaneously. This does not appear to be documented anywhere.
 * **Affected devices:**
   * `RIGOL TECHNOLOGIES,DS1104Z Plus,DS1ZC242001706,00.04.05.SP2`

### DP832

#### Ethernet latency

 * **Symptom:** Ethernet latency spikes by 30-50ms regularly.
 * **Replicate:** `ping -i 0.2 ${psu-ip}`
 * **Solution:** None found.
 * **Hypothesis:** System firmware includes interrupt-driven housekeeping routines that periodically block the rapid servicing of ethernet traffic.
 * **Affected devices:**
   * `RIGOL TECHNOLOGIES,DP832,DP8C233203778,00.01.16`