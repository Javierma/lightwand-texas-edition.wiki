Although by importing the project interruptions should work, here it is the explanation of how to configure the interrupts in Code composer Studio so you can know how to configure interrupts in other projects:

    1. Open the file with the microcontroller name followed by _startup_css.c
    
    2. Go to the section where you will see the following code, or a similar one:
    //*****************************************************************************
    //
    // External declarations for the interrupt handlers used by the application.
    //
    //*****************************************************************************
    // To be added by user

    3. Below the section, add as many interrupt function/handlers headers as you wish. For example, 
    to create a handler for interrupts in port B, you can add the line static void GPIOPortB_Handler(void);

    4. Go to the next section, which should be similar to the following:
    //*****************************************************************************
    //
    // The vector table.  Note that the proper constructs must be placed on this to
    // ensure that it ends up at physical address 0x0000.0000 or at the start of
    // the program if located at a start address other than 0.
    //
    //*****************************************************************************
    #pragma DATA_SECTION(g_pfnVectors, ".intvecs") 
    void (* const g_pfnVectors[])(void) =
    {
        (void (*)(void))((uint32_t)&__STACK_TOP),
                                                // The initial stack pointer
        ResetISR,                               // The reset handler
        NmiSR,                                  // The NMI handler

    5. Following the example, find the line for port B, which looks like the following:
        IntDefaultHandler,                      // GPIO Port B

    6. Change IntDefaultHandler by GPIOPortB_Handler or any other name. If the example is followed, the modified 
    line should look like this:
        GPIOPortB_Handler,                      // GPIO Port B

Save the file. Now you should be able to write the interrupt function.

Important note: If the names match but there are problems compiling, it may be required to add the following include instructions:
 - #include "path_to_tivaware/inc/tm4c123gh6pm.h"
 - #include "path_to_tivaware/driverlib/interrupt.h"