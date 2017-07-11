****__Work items below are not necessarily listed in priority order.__****

***

## Summary
<HTML>
<TABLE><tr><th colspan=3>Type of work</th><th colspan=2>Modules</th><th rowspan=2>Description</th></tr>
<tr><th>Design</th><th>Develop</th><th>Doc</th><th>Calibrate (lab)</th><th>RX (sensor)</th></tr>
<tr align="center" valign="middle"><td> </td><td>X</td><td> </td>  <td> </td><td>X</td>
<td align="left">Provide a <i>Gnu Radio module</i> for applying the calibration data to an RX stream.</td></tr>

<tr align="center" valign="middle"><td> </td><td>X</td><td> </td>  <td>X</td><td> </td>
<td align="left">Provide capability to <i>step the amplitude calibration tool's frequency</i> to follow a stepping signal generator.</td></tr>

<tr align="center" valign="middle"><td> </td><td> </td><td>X</td>  <td> </td><td>X</td>
<td align="left">Specify in full detail the intended/recommended use of <i>file name metadata</i> for choosing a calibration file.</td></tr>

<tr align="center" valign="middle"><td>X</td><td>X</th><td> </td>  <td>X</td><td>X</td>
<td align="left">Support <i>additional radio types</i>. At least: Nuand bladeRF, RTL-SDR.</td></tr>

<tr align="center" valign="middle"><td> </td><td> </td><td>X</td>  <td>X</td><td>X</td>
<td align="left">More precise specification of the <i>file header metadata.</i></td></tr>

<tr align="center" valign="middle"><td>X</td><td>X</th><td> </td>  <td>X</td><td>X</td>
<td align="left">Accommodate radios for which the required gain correction is not a function of frequency alone. </td></tr>

<tr align="center" valign="middle"><td>X</td> <td> </td><td> </td>  <td>X</td><td>X</td>
<td align="left">Provide a corresponding ability for calibration in <i>frequency.</i></td></tr>

<tr align="center" valign="middle"><td>X</td> <td></td><td> </td>  <td> </td><td> </td>
<td align="left">Clarify policy re: a corresponding ability for calibration of <i>DC offset.</i></td></tr>

</table>
</HTML>

***

## Details, Notes

* _Develop SW (RX-time):_ **Provide a Gnu Radio module for applying the calibration data to an RX stream.**

    * Ought to be integrated w/ existing UHD and OsmoSDR source blocks. TBD whether that's better done by modifying them or by wrapping them.
    * Clarify policy re: data file search path.
	
* _Develop Feature (calibration-time):_ Provide capability to **step the amplitude calibration tool's frequency** to follow a stepping signal generator.

	(_Controlling_ a signal generator via GPIB, however, is _not _a goal for this project. Such a tool has already been developed by NIST/NTIA, and a better approach would be to interface their code with GNU radio -- should a volunteer be interested in such development!)

* _Doc (RX-time):_  Specify in full detail the intended/recommended use of **file name metadata** for choosing a calibration file.

* _Feature Devel (calibration & RX time):_  **Accommodate (and validate with) additional radio types.** At least: Nuand bladeRF, RTL- SDR.

    * bladeRF has some self-calibration tools – how to interoperate with those?
    * RTL-SDR positioning: we know it will never be a precision instrument! Intent is to make the outputs of different units sufficiently comparable to each other that they can be used effectively together (e.g. in arrays).
    * Policy question: if intent is to be independent of radio type, then does this project really belong under OsmoSDR?

* _Doc:_  Publish a more precise **specification of the file header metadata** (even though the current RX-time SW skips all of it)
    * Clarify policy re: back-compatibility to Ettus DC offset files.
        * I suspect that UHD doesn't even apply those DC corrections to an RX stream! If we provide a DC correction capability analogous to this existing amplitude-correction capability, then are the Ettus numbers the right ones to use? If they aren't the right data for our DC correction to use, then does our appearance of file-level interoperability only invite mistakes? 


* _Design / Develop Feature:_ accommodate radios for which the required gain correction is not a function of frequency alone. 

    For example, USRP/UBX, there is a slight interaction between the frequency and the front and analog gain, whereby the highest gain cannot quite be attained at the highest frequency. As another example, the Nuand bladeRF has two front and receive gain controls, and we have not determined how they may interact with each other and/or with the frequency.

* _Develop (calib. & RX): _ **Provide a corresponding ability for calibration in _frequency_.**

	
* _Doc & Design:_  **Clarify policy re: a corresponding ability for calibration of DC offset.**  

    The issue is coexistance (maybe interoperability) with an existing, SDR-specific DC offset ability. Their layer will be unaware of ours, and we want to do the RX-time correction once, not twice.

    So if we do find an SDR-native DC offset file, should we ...

    * Read & apply it?
        * If it's found in the "right" directory for our RX-time cal files?
        (i.e. do we assume that the user, by putting the file there, is instructing our RX block to use it in all cases?)
        * If it's in an SDR-specific directory/file?
        (This _sounds_ wrong, but don't rule it out w/o investigation. Ettus DC offset files might not be applied by UHD, and in that case maybe we want to read & apply them.)

    * Assume the SDR's library will apply its own, so we should _not _apply ours even if we have one?
        * This way we don't need to read or apply theirs _or_ ours.
        * Requires checking for existence of SDR-specific directories & filenames.  
            * If filenames are keyed to an SDR serial #, should we assume they'll work with the radio that's actually connected? Or do we need to check the radio/dboard serial numbers? _(ugh)_

    * Snoop the SDR's library for clues at SDR-init time, and apply our corrections only if the SDR "seems not to have already done it" ?
        * Too elaborate -- software would be a hairball

***


***
