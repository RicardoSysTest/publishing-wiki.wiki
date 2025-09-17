In the context of Analog-to-Digital Converters (ADC), three key concepts are crucial for understanding their performance and accuracy: 

* Resolution. 
* Sampling Rate. 
* Calibration.

## 1. Resolution
Refers to the number of discrete values (steps) the ADC can produce over the range of analog input values, higher resolution means finer granularity and more precise digital representation of the analog signal. Is measured in Bits:

* An 8-bit ADC can represent 256 level (2^8)
* An 12-bit ADC can represent 4096 level (2^12)

For example 12-bit ADC with a 0-5V input range: Each step = 5V/4096 = 1.22mV

## 2. Sampling Rate

The number of times per second the ADC samples the analog signal. Sample Rate is measure Samples per second (SPS) or Hz. Higher sampling rate captures fast-changing signals more accurately. Nyquist Theorem define that To digitize a 1 kHz signal, you need at least a 2 kHz sampling rate:
* Sampling rate ≥ 2 × highest frequency of the signal.

## 3. Calibration 

The process of adjusting the ADC to correct for errors and improve accuracy. We can classify three types of Errors: 

1. Offset error: Output is shifted from the true value.
2. Gain error: Output scale is incorrect. 
3. Non-Linearity: Output doesn't follow a straight line with input.  