# Zepto kernel - a minimal kernel over cortex M7

## Resources

* Kernel Purpose.
* Cortex-M7 programming model.

***

### Kernel Purpose :
zepto_kernel should work in Handler mode with privileged level using main stack pointer (MSP). Tasks of zepto kernel should be executed in thread mode with unprivileged level using proces stack pointer (PSP).

***

### Cortex-M7 programming model :
The following information is refered to "**ARM Cortex-M7 Devices Generic User Guide**" here is the [link](http://infocenter.arm.com/help/topic/com.arm.doc.dui0646a/DUI0646A_cortex_m7_dgug.pdf).

Cortex Mx has 2 execution modes:
* **Thread mode**: Executes application software. The processor enters thread mode when it comes out of reset.
* **Handler mode**: Handles exceptions. The processor returns to Thread mode when it has finished all exception processing.

Also there are privileged levels for SW execution:
* **Unprivileged**:
   * Has limited access to system registers using the MSR and MRS instructions, and cannot use the instruction to mask interrupts.
   * Cannot access the system timer, NVIC, or system control block.
   * Might have restricted access to memory or peripherals. Unprivileged software executes at the unprivileged level
* **Privileged**: the software can use all the instructions and has access to all resources. Privileged software executes at the privileged level.
						
The **CONTROL** register controls the _stack_ used and the _privilege_ level for software execution when the processor is in **thread** mode and indicates whether the _FPU_ state is active. 
* **SPSEL** field: defines the currently active _stack pointer_:
    * 0 = MSP is the current stack pointer.
    * 1 = PSP is the current stack pointer.
In Handler mode this bit reads as zero and ignores writes. The Cortex®-M7 processor updates this bit automatically on exception return.
* **nPRIV** field: defines the **thread** mode privilege level:
    * 0 = Privileged.
    * 1 = Unprivileged.
						
**Handler mode** always uses the **MSP**, so the processor ignores explicit writes to the active stack pointer bit of the **CONTROL** register when in **Handler** mode. The exception entry and return mechanisms automatically update the **CONTROL** register based on the **EXC_RETURN** value.

By default, **thread** mode uses the **MSP**. To switch the stack pointer used in thread mode to
the **PSP**, either:
* Use the **MSR** instruction to set the **CONTROL.SPSEL** bit, the current active stack pointer bit, to 1.
* Perform an exception return to thread mode with the appropriate **EXC_RETURN** value.

When changing the stack pointer, software must use an **ISB** instruction immediately after the **MSR** instruction. This ensures that instructions after the **ISB** instruction execute using the new stack pointer.