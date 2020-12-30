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
Using Connector A1 on Base Shield, Translates to PA0 and PA1
//enable Clock for GPIO
//set GPIO mode for PA0 and PA1 to analog mode (mode 11)
//enable Clock for ADC
// Calibrate
	/* The internal analog calibration is kept if the ADC is disabled (ADEN=0) or if the ADC voltage reference is disabled (ADVREGEN = 0). */
	/* Calibration can only be initiated when the ADC is disabled (when ADEN=0) */
	/* (1) Ensure that ADEN = 0 */
	/* (2) Clear ADEN */
	/* (3) Set ADCAL=1 */
	/* (4) Wait until EOCAL=1 */
	/* (5) Clear EOCAL */
// ADC Options
	/* (1) Select PCLK by writing 11 in CKMODE */
	/* (2) Select the auto off mode */
	/* (3) Select 10 bit resolution */ Völlig Ausreichend für den Usecase.



