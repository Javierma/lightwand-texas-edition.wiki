Here you will see a code example to detect and handle interrupts in Port B pins. In order to do so, the steps to be followed are:
 
    1. Enable interrupts and define the header of the interrupt functions or handlers. If not done, check how to
    do it [here](https://github.com/Javierma/lightwand-texas-edition/wiki/Enable-interruptions--in-Code-Composer-Studio)

    2. Add a function to define the behavior of the pins and what should be detected (high level, low level, rising edge or falling edge). 
    This can be an example code for PB0 and PB1 pins, detecting falling edges:
        void config_interrupt_pins(void)
        {
	        volatile unsigned long delay;
	        SYSCTL_RCGC2_R |= 0x00000002;   	//  activate clock for Port B
	        delay = SYSCTL_RCGC2_R;                 //  allow time for clock to stabilize
	        GPIO_PORTB_DIR_R = 0x00;               // make PB0,1 in
	        GPIO_PORTB_AFSEL_R &= ~0x03;           // disable alt funct on PB0,1
	        GPIO_PORTB_DEN_R |= 0x03;	      //enable PB0 and 1 as I/O
	        GPIO_PORTB_PCTL_R &= ~0x000000FF;    //Configure PB0 and 1 as GPIO
	        GPIO_PORTB_AMSEL_R &= ~0x03;         // disable alt funct on PB0,1
	        GPIO_PORTB_IS_R &= ~0x03;            //PB0 and 1 are edge sensitive
	        GPIO_PORTB_IBE_R &= ~0x03;            //Disable both edges for PB0 and 1
	        GPIO_PORTB_IEV_R &= ~0x03;            //Detect falling edge in PB0 and 1
	        GPIO_PORTB_ICR_R = 0x03;              // ack, clear interrupt flags 0 and 1
	        GPIO_PORTB_IM_R |= 0x03;              // arm interrupt on PB0 and PB1
	        NVIC_PRI0_R = (NVIC_PRI0_R&0xFFFF8FFF)|0x00007000;         //Set priority bits for port B
	        NVIC_EN0_R = 0x00000002;            // (h) enable interrupt 1 in NVIC (seen in IRQ). Interrupt one is bit 1
	        IntMasterEnable();			//Enable global interrupts
        }

    3. Add the interrupt handler code. Following the interrupt enable example, the handler will be GPIOPortB_Handler
        void GPIOPortB_Handler(void)
        {
            //Add your code here
        }

Now you should be able to detect the falling edge interrupts in PB0 and PB1 pins

Full information of how interrupts work and behave can be found at [http://users.ece.utexas.edu/~valvano/Volume1/E-Book/C12_Interrupts.htm](http://users.ece.utexas.edu/~valvano/Volume1/E-Book/C12_Interrupts.htm)