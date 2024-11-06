# Overview

This project involves designing a smart energy monitor to be utilized within a smart home, which displays the energy usage by appliances, to ensure for better management of energy within households. This project can be seperated into two seperate components: 
* Analog circuitry 
* Embedded software development


![image](https://github.com/user-attachments/assets/5106ae57-aaeb-4483-84c3-0c2fe049fd04)

# Analog cicruitry
Within design and testing of our circuitry, a variable load is utilized to simulate the energy usage, comprising of an inductor of 4mH and a variable resistor which adjusts to simulate different environments. In this project a low voltage source (14 V<sub>RMS</sub>  is utilized, as we are considering a more scaled down system. 

## Current Sensing and Voltage Sensing
To begin with, we wish to sense the current and voltage drawn by the variable load in order to calculate an accurate reading for the power drawn by the source. This involves both a current sensing circuit and a voltage sensing circuit. 

### Current sensing circuitry
The current sensing circuit comprises of a shunt resistor that is connected in series to the load. This shunt resistor is of minute resistance, as we wish to produce an accurate measurement that correlates to the current going through the load. Microcontrollers prefer to process voltage signals rather than current signals. Therefore within this circuit, we utilize the voltage across the shunt resistor (V<sub>is</sub>), which serves as a representative of the current that goes through the variable load. From our calculations (shown below), we have calculated a shunt resistor value of 0.565 Ω ohms. Within our design considerations, we wish to ensure the clearest possible signal and minimized power dissipation. To minimize power dissipation, a resistor value is used as possible to the calculated value. As a result, signal to noise ratio is also maximised, improving the quality of the signal. As a result, our team has decided on utilizing a 0.5 Ω ohm resistor, which is the closest possible resistance to the calculated 0.565 Ω ohms, fulfilling our design specifications. This is also because we are limited by the resources we possess. This 0.5 Ω ohm resistance is comprised of two 1 Ω ohm resistors connected in parallel, which results in an equivelant resistance of 0.5 Ω ohm. This is also because we are limited in the resistors we possess.

In conjuction with the shunt resitor, two zener diodes are connected in series, to prevent sudden accidental voltage surges that could happen.




### Voltage sensing circuitry
Within our voltage sensing circuit, a voltage signal is produced that is representative of the voltage drawn by the load. However, as the microcontroller we utilize is only able to process low voltages (0-5V), we must step down this signal, to allow it to be processed by the microcontroller. To achieve this, a voltage divider is utilized across the two terminals of the AC source. A voltage divider consists of two resistors connected in series. The two resistors are selected based upon the voltage we wish to step down to. Within our project we wish to step down our 14V AC source to 2V<sub>pk-pk</sub> signal. From our calculations, we arrived at a ratio of R<sub>a</sub> to R<sub>b</sub> of 1:20.786. The calculations of the ratio of resistors chosen are shown below. The voltage across R<sub>b</sub> is our stepped down voltage which is representative of the voltage measured from the variable load. When choosing our resistor values, again design considerations must be made. We want to choose larger resistors, which allow for power dissipation to be minimized and signal to noise ratio (SNR) to be minimized, aswell as not being to large to where sensitivity is affected. We also must consider the resistors we have avaiable. Based upon these design considerations, R<sub>a</sub> was chosen to be 470k Ω ohms, whereas, R<sub>b</sub> was chosen to be 22k Ω ohms, which results in a ratio of R<sub>a</sub> to R<sub>b</sub> of 1:21.36.

Similairly with the current sensing circuitry, zener diodes are connected in parallel to R<sub>b</sub>, in case of random, unexpected voltage surges that may arise.

The voltage of the across R<sub>b</sub> is then passed onto the next stage - signal conditioning

## Signal conditioning circuitry

Within this project, signal conditioning refers to level shifting, amplificaiton and noise reduction in order to utilize a signal that is fully usable by the microcontroller. Our current sensing signal aswell as our voltage sensing signal, both dip below zero(show image of signal from LTSpice), however this will not be recognized by the microcontroller as it only utilizes voltages within the range of 0-5V as mentioned prior. As a result, we must **level shift** both the voltage and the current sensing signal. Beyond this point, we also need to ensure that any unwanted electrical noise from the environment is filtered out to generate a clear signal. This is done through the use of a passive low pass filter RC circuit. We designed for a corner frequency of 10kHz, as our sampling frequency for our ADC is 10kHz. This thus reduces the noise picked up by the ADC.

## Voltage Regulation
A voltage regulator was utilized as we have multiple components of our design that require a stable DC voltage. These involve our OP-AMPS, which require a positive 5V power supply, our ATMEGA328P, aswell as our seven segment display and bluetooth module. We derived 5V from a 14Vrms sinusoidal signal, by first passing the signal into a half-wave rectifier circuit, which is then followed by a capacitor at the input terminal of the regulator. The circuitry can be seen below

## Comparators
A comparator was utilized to detect the rising edge of our voltage signal. This is so we are aware of when the signal starts.

# Embedded software
Our embedded software refers to the code within the microcontroller that reads the signals and makes certain calculations based of the input. Multiple peripherals were used such as, ADC, Timers and UART. Our embedded software was also utilized to control the seven segment display.

## ADC (Analog-to-Digital Converter)
The ADC is responsible for sampling both voltage and current signals at a rate of 10 kHz. This frequency was chosen to capture an accurate representation of the 500 Hz signal waveforms while allowing the microcontroller to perform calculations between samples. Each sample is converted to a digital value within the microcontroller’s 0–5V range, achieved by prior level shifting and signal conditioning in the analog circuitry. A 10-bit resolution is configured to provide precise readings, with a reference voltage of 5V, ensuring compatibility with the microcontroller's processing capabilities.

## Timer
The timer peripheral is configured to handle the sampling interval. It generates an interrupt every 100 µs, triggering the ADC to sample the input signal at the required 10 kHz rate. This setup is precise enough to maintain the chosen sampling rate for both voltage and current channels, ensuring synchronization and reliable data acquisition for accurate power calculations.

## UART (Universal Asynchronous Receiver-Transmitter)
The UART interface enables communication between the microcontroller and a remote monitoring system. It transmits the collected data over serial communication at a baud rate of 9600, a speed chosen for its balance between reliability and speed given the available data bandwidth. Each transmission cycle includes formatted voltage and current readings, facilitating easy data logging and analysis in external applications, like Excel.

## External Interrupts
External interrupts are configured to trigger on the rising edge of the conditioned signal from the comparator. This setup identifies the start of each cycle, ensuring that all measurements align consistently with the waveform’s phase. This alignment is essential for calculating the phase difference between voltage and current, which is used to determine power factor.

## Math
Once the samples are attained, they are then passed into the math functions, which calculate the RMS Voltage and currents aswell as the average power across the load. As rms requires an integral, we utilized a Riemman sum to approximate the area underneath the voltage, current and power waveforms, to improve accuracy.

## Seven-Segment Display
The seven-segment display in this project provides a user-friendly interface to show power measurements in real-time. It operates by lighting specific segments to represent each digit. The display is controlled by the microcontroller, which sends appropriate signals to illuminate the correct segments, updating based on calculated values. This ensures users can quickly and easily interpret the power consumption data.

Each peripheral’s settings have been tailored to provide accurate, synchronized sampling and reliable data transfer, meeting the project’s requirement for real-time monitoring of energy usage.







