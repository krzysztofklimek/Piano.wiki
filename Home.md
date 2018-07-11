Task was to write the appropriate software for using the microcontroller as a 'piano'. It is possible to play on the piano through the buttons s3, s4, s5, s6. The device has two modes, simple mode and continuous mode. In simple mode, pressing buttons will result in turning on the corresponding diode and emitting sound by the speaker through one sound, in a continuous mode the sound and the corresponding diode is last as long as the buttons are pressed. It is also possible to select the frequency of sounds by selecting the low mode or high mode:

Low model:

* S3: FA4 (349,228Hz)
* S4: MI4 (329,628Hz)
* S5: RE4 (293,665Hz)
* S6: DO4 (261,626Hz)


High mode:

* S3: DO5 (523,251Hz)
* S4: SI4 (493,883Hz)
* S5: LA4 (440,000Hz)
* S6: SOL4 (391,995Hz)

Button S2 will be responsible for the change of the mode, after one press it will change mode from low frequency to the high frequency and turn on diode LED2 or vice versa. holding the button longer than two seconds will change mode from simple to continuous and turn on diode LED1 or vice versa.
