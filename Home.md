# Willkommen im Nucleo-Wecker Wiki!

## Gruppe C: Wecker ausschalten/Snooze per Joystick (und kapzitivem Toch-Modul)

## Programmablaufplan
Zur grundlegenden Programmgestaltung sind folgende Flowcharts zu beachten.

### Main Menu 
![Main Menu Flow Chart](https://user-images.githubusercontent.com/47591496/101980725-d4895480-3c67-11eb-875f-f7f7a2ad7f46.png)

### Programmablauf
![Programm Flow Chart](https://user-images.githubusercontent.com/47591496/101980727-d6ebae80-3c67-11eb-8970-d66862b4dfb3.png)

### Einstellungs Menü
![Einstellungs Menu Flow Chart](https://user-images.githubusercontent.com/47591496/101980728-d8b57200-3c67-11eb-9f93-04030c5f7e02.png)

##Joystick
https://wiki.seeedstudio.com/Grove-Thumb_Joystick/
Using ADC 

## ADC
Some info about using Analog Digital Converter.

### ADC voltage regulator(ADVREGEN)
The ADC has a specific internal voltage regulator:
- must be enabled and stable before using the ADC
- uses a buffered copy of the internal voltage reference
- always enabled when the main voltage regulator is in normal Run mode (MR mode, with the device operating either in Run or Sleep mode).

ADVREG enable sequence:
ADVREGEN=1 OR  ADCAL=1 OR ADEN=1

### Calibration (ADCAL)
The ADC has a calibration feature:
- until the next ADC power-off
- must not use the ADC during calibration
- should be performed before starting A/D conversion
- removes the offset error which may vary from chip to chip due to process variation

The calibration is initiated by software by setting bit ADCAL=1. Calibration can only be initiated whenthe ADC is disabled (when ADEN=0). ADCAL bit stays at 1 during all the calibration sequence. It is then cleared by hardware as soon the calibration completes. The internal analog calibration is kept if the ADC is disabled (ADEN=0) or if the ADC voltage reference is disabled (ADVREGEN = 0).

### ADC on-off control (ADEN, ADDIS, ADRDY)
- At power-up, the ADC is disabled (ADEN=0)
- ADC needs a stabilization time (tSTAB) before it starts converting accurately
- Set ADEN=1 to enable the ADC. The ADRDY flag is set as soon as the ADC is ready for operation.
- Set ADDIS=1 to disable the ADC and put the ADC in power down mode. The ADEN and ADDIS bits are then automatically cleared by hardware as soon as the ADC is fully disabled.
- Conversion can then start by setting ADSTART to 1 or by external Trigger

### ADC usage
Follow this procedure to enable the ADC:
1. Clear the ADRDY bit in ADC_ISR register by programming this bit to 1.
2. Set ADEN=1 in the ADC_CR register.
3. Wait until ADRDY=1 in the ADC_ISR register (ADRDY is set after the ADC startup time). This can be handled by interrupt if the interrupt is enabled by setting the ADRDYIE bit in the ADC_IER register.

Follow this procedure to disable the ADC:
1.Check that ADSTART=0 in the ADC_CR register to ensure that no conversion is ongoing. If required, stop any ongoing conversion by writing 1 to the ADSTP bit in the ADC_CR register and waiting until this bit is read at 0. 
2. Set ADDIS=1 in the ADC_CR register.
3. If required by the application, wait until ADEN=0 in the ADC_CR register, indicating that the ADC is fully disabled (ADDIS is automatically reset once ADEN=0).
4. Clear the ADRDY bit in ADC_ISR register by programming this bit to 1 (optional).

### Configuring the ADC
- Software must write to the ADCAL and ADEN bits in the ADC_CR register if the ADC is disabled (ADEN must be 0).
- Software must only write to the ADSTART and ADDIS bits in the ADC_CR register only if (ADEN = 1 and ADDIS = 0). 
- Software must only write to the ADSTP bit in the ADC_CR register if (ADSTART = 1 and ADDIS = 0).
Note:There is no hardware protection to the above rules. May result in undefined state. To correct (clear ADEN=0 and all the bits in the ADC_CR register).

### Channel selection (CHSEL, SCANDIR)
- up to 19 multiplexed channels
- 16 analog inputs from GPIO pins (ADC_INx)
- 3 internal analog inputs (Temperature Sensor, Internal Reference Voltage, LCD_VLCD1 channel)
It is possible to convert a single channel or a sequence of channels. The sequence of the channels to be converted can be programmed in the ADC_CHSELR channel selection register: each analog input channel has a dedicated selection bit (CHSELx).
The order in which the channels will be scanned can be configured by programming the bit SCANDIR bit in the ADC_CFGR1 register:
- SCANDIR=0: forward scan Channel 0 to Channel 18
- SCANDIR=1: backward scan Channel 18 to Channel 0

###Single conversion mode (CONT=0)
In Single conversion mode, the ADC performs a single sequence of conversions, converting all the channels once. This mode is selected when CONT=0 in the ADC_CFGR1 register. Conversion is started by either:
-Setting the ADSTART bit in the ADC_CR register
-Hardware trigger event
Inside the sequence, after each conversion is complete:
-The converted data are stored in the 16-bit ADC_DR register
-The EOC (end of conversion) flag is set
-An interrupt is generated if the EOCIE bit is set
After the sequence of conversions is complete:
-The EOS (end of sequence) flag is set
-An interrupt is generated if the EOSIE bit is set
Then the ADC stops until a new external trigger event occurs or the ADSTART bit is set again.
Note:To convert a single channel, program a sequence with a length of 1.


###Continuous conversion mode (CONT=1)
In continuous conversion mode, when a software or hardware trigger event occurs, the ADC performs a sequence of conversions, converting all the channels once and then automatically re-starts and continuously performs the same sequence of conversions. This mode is selected when CONT=1 in the ADC_CFGR1 register. Conversion is started by either:
- Setting the ADSTART bit in the ADC_CR register
- Hardware trigger event
Inside the sequence, after each conversion is complete:
- The converted data are stored in the 16-bit ADC_DR register
- The EOC (end of conversion) flag is set
- An interrupt is generated if the EOCIE bit is set
After the sequence of conversions is complete:
- The EOS (end of sequence) flag is set
- An interrupt is generated if the EOSIE bit is set
Then, a new sequence restarts immediately and the ADC continuously repeats the conversion sequence.
Note: To convert a single channel, program a sequence with a length of 1. It is not possible to have both discontinuous mode and continuous mode enabled: it is forbidden to set both bits DISCEN=1 and CONT=1.

### Starting conversions (ADSTART)
Software starts ADC conversions by setting ADSTART=1. When ADSTART is set, the conversion: 
- Starts immediately if EXTEN = 00 (software trigger)
- At the next active edge of the selected hardware trigger if EXTEN ≠ 00
The ADSTART bit is also used to indicate whether an ADC operation is currently ongoing. It is possible to re-configure the ADC while ADSTART=0, indicating that the ADC is idle. The ADSTART bit is cleared by hardware:
- In single mode with software trigger (CONT=0, EXTEN=00)
At any end of conversion sequence (EOS=1)
-In discontinuous mode with software trigger (CONT=0, DISCEN=1, EXTEN=00)
At end of conversion (EOC=1)
- In all cases (CONT=x, EXTEN=XX)
After execution of the ADSTP procedure invoked by software (see Section 14.3.13: Stopping an ongoing conversion (ADSTP) on page 308)
Note:In continuous mode (CONT=1), the ADSTART bit is not cleared by hardware when the EOS flag is set because the sequence is automatically relaunched. When hardware trigger is selected in single mode (CONT=0 and EXTEN = 01), ADSTART is not cleared by hardware when the EOS flag is set. This avoids the need for software having to set the ADSTART bit again and ensures the next trigger event is not missed.


