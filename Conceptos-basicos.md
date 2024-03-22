## En primera instancia tenemos estos valores que son los ideales para trabajar con el pic 18f4550

`#pragma config PLLDIV = 2, CPUDIV = OSC1_PLL2, USBDIV = 2`

`#pragma config FOSC = HSPLL_HS, FCMEN = OFF, IESO = OFF`

`#pragma config PWRT = OFF, BOR = OFF, BORV = 3, VREGEN = OFF`

`#pragma config WDT = OFF`

`#pragma config WDTPS = 32768`

`#pragma config CCP2MX = ON, PBADEN = OFF, LPT1OSC = OFF, MCLRE = ON`

`#pragma config STVREN = ON, LVP = OFF, ICPRT = OFF, XINST = OFF`

`#pragma config CP0 = OFF,CP1 = OFF, CP2 = OFF, CP3 = OFF`

`#pragma config CPB = OFF, CPD = OFF`

`#pragma config WRT0 = OFF, WRT1 = OFF, WRT2 = OFF, WRT3 = OFF`

`#pragma config WRTC = OFF, WRTB = OFF, WRTD = OFF`

`#pragma config EBTR0 = OFF, EBTR1 = OFF, EBTR2 = OFF, EBTR3 = OFF`

`#pragma config EBTRB = OFF `


en mencionado pic tenemos puertos analogicos, AN0, etc..., si queremos trabajar con todos esos puertos digitales, segun la documentacion
hay que configurar ese ecenario con la siguiente linea de codigo
`ADCON1bits.PCFG=0x0f;`

la seleccion del puerto del pin se la selecciona de la siguiente manera
`TRISAbits.RA0`
y sirve para definir si el puerto en ecencia sera de entrada o de salida
`LATAbits.LA0` 
sirve para  establecer el valor en el pin especifico A0
`PORTAbits.RA1`
recibira un valor 1 o 0, y es de lectura
