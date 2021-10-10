## General Purpose Registers

The internal RAM is organized as 256 x 4-bit general purpose registers divided into two register set: Main and Additional.

### Main Register Set
Divided into four banks B0..B3, each of which contains 4 pages of 8 nibbles:

Bank 0
> Page 0: R0 .. R7  
> Page 1: R8 .. R15  
> Page 2: R16 .. R23  
> Page 3: R24 .. R31  

Bank 1
> Page 0: R0 .. R7  
> Page 1: R8 .. R15  
> Page 2: R16 .. R23  
> Page 3: R24 .. R31  

Bank 2
> Page 0: R0 .. R7  
> Page 1: R8 .. R15  
> Page 2: R16 .. R23  
> Page 3: R24 .. R31  

Bank 3
> Page 0: R0 .. R7  
> Page 1: R8 .. R15  
> Page 2: R16 .. R23  
> Page 3: R24 .. R31  

Instructions can use any of the 32 nibbles of the current bank of the main register set, as a source, destination, or both.  
Up to 8 adjacent registers within the same page can be combined to handle up to 32-bit data. The little—endian order is used.

### Additional Register Set
Repeats the structure of the main register set, but can only be used to copy values from/to the main register.

## Special Function Registers

There a 16 x 4-bit registers. Writing to these registers does not always correspond to their contents, therefore different descriptions for reading and writing are given.

### SR0
Interrupt flags.  
  
*READ:*
- SR0.0 — Timer0 interrupt flag
- SR0.1 — Timer1 interrupt flag
- SR0.2 — Buttons interrupt flag
- SR0.3 — Inductive serial port (ISR) interrupt flag
  
*WRITE:*
- No effect
	
### SR1
ISR interrupt flags. 
  
*READ:*
- SR1.0 — ISR receive interrupt flag, through buffer (even if with an error)
- SR1.1 — ISR receive interrupt flag, through (SA)  
- SR1.2 — ISR transmit interrupt flag, through buffer  
- SR1.3 — ISR transmit interrupt flag, through (SA)  
  
*WRITE:*
- Any value clears SR1 and SR0.3

### SR2
Some flags associated with ISR.  
  
*READ:* 
- SR2.0 — ISR receive error  
- SR2.1 — ?  
- SR2.2 — ?  
- SR2.3 — ?  
  
*WRITE:*
- Any value clears SR2
	
### SR3
  
*READ:*
- SR3.0 — Timer1 overflow flag, clearing by reading  
- SR3.1 — ? (always 0)  
- SR3.2 — ? (always 0)  
- SR3.3 — ? (always 0)  
  
*WRITE:*  
ISR control.  
- SR3.0  
		0: Transmit/receive through ISR buffer registers  
		1: Transmit/receive from/to SRAM through (SA) (Number of transmitted bytes = 256 - SA % 256)  
- SR3.1  
		0: Transmitter disable  
		1: Transmitter enable  
- SR3.2 — ?  
- SR3.3 — ?
	
### SR4
  
*READ:*
- SR4.0 — Timer0 overflow flag, clearing by reading  
- SR4.1 — ? (always 0)  
- SR4.2 — ? (always 0)  
- SR4.3 — ? (always 0)  
  
*WRITE:*  
ISR control.  
- SR4.0  
		1: Start ISR transmitting  
- SR4.1  
		1: ? Receiver enable  
- SR4.2 — ?  
- SR4.3 — ?
	
### SR5
ISR buffers, most significant nibble.  

*READ:*  
ISR receive data buffer  
- Get received/transmitted data (if SR4.1 = 1)  
  
*WRITE:*  
ISR transmit data buffer  
- Loads data to be transmitted  
	
### SR6
ISR buffers, least significant nibble.  

*READ:*  
ISR receive data buffer  
- Get received/transmitted data (if SR4.1 = 1)  
  
*WRITE:*  
ISR transmit data buffer  
- Loads data to be transmitted
	
### SR7
Button interrupt flags.  
  
*READ:*
- SR7.0 — LEFT  
- SR7.1 — RIGHT  
- SR7.2 — TRANSMIT  
- SR7.3 — MODE  
  
*WRITE:*
- Any value clears SR7 and SR0.2
	
### SR8
Button pressed flags.  
  
*READ:*
- SR8.0 — 1 while LEFT is pressed  
- SR8.1 — 1 while RIGHT is pressed  
- SR8.2 — 1 while TRANSMIT is pressed  
- SR8.3 — 1 while MODE is pressed  
  
*WRITE:*
- No effect
	
### SR9
Timer1 interrupt flags.  
  
*READ:*
- SR9.0 — Timer1 stopwatch clear flag (LEFT is pressed while the stopwatch is stopped)  
- SR9.1 — Timer1 stopwatch split flag (LEFT is pressed while the stopwatch is running)  
- SR9.2 — Timer1 overflow flag  
- SR9.3 — Timer1 stopwatch running flag (RIGHT is pressed)  
  
*WRITE:*
- SR9.0  
		1: Clear SR9.0, if after that SR9 == 0 clear SR0.1  
- SR9.1  
		1: Clear SR9.1, if after that SR9 == 0 clear SR0.1  
- SR9.2  
		1: Clear SR9.2, if after that SR9 == 0 clear SR0.1  
- SR9.3  
		1: Clear SR9.3, if after that SR9 == 0 clear SR0.1  
		
### SR10
Timer1 value and control.  
  
*READ:*
- Timer1 1/100 sec. BCD
  
*WRITE:*
- SR10.0  
		1: Timer1 Stopwatch special mode  
- SR10.1  
		1: Timer1 reset (SR10 ← 0) (cancels Stopwatch mode)  
- SR10.2  
		1: Timer1 stop (cancels Stopwatch mode)  
- SR10.3  
		1: Timer1 start (cancels Stopwatch mode)  
		
### SR11
Timer1 split value (when the LEFT is pressed while the stopwatch is running SR11 ← SR10).
  
*READ:*
- Split value.  
  
*WRITE:*
- No effect.  
	
### SR12
Timer0 interrupt flags.  
  
*READ:*
- SR12.0 — Timer0 overflow flag
- SR12.1 — Set every 1/4 sec.
- SR12.2 — Set every 1/16 sec.
- SR12.3 — Set every 1/32 sec.
  
*WRITE:* 
- SR12.0  
		1: Clear SR12.0, if after that SR12 == 0 clear SR0.0
- SR12.1  
		1: Clear SR12.1, if after that SR12 == 0 clear SR0.0
- SR12.2  
		1: Clear SR12.2, if after that SR12 == 0 clear SR0.0
- SR12.3  
		1: Clear SR12.3, if after that SR12 == 0 clear SR0.0

	
### SR13
Timer0 interrupt control.  
  
*READ:*
- SR12.0 — Timer0 overflow interrupt disabled  
- SR12.1 — Timer0 1/4 sec. interrupt disabled  
- SR12.2 — Timer0 1/16 sec. interrupt disabled  
- SR12.3 — Timer0 1/32 sec. interrupt disabled  
  
*WRITE:*  
- SR12.0  
		1: Disable Timer0 overflow interrupt  
- SR12.1  
		1: Disable Timer0 1/4 sec. interrupt  
- SR12.2  
		1: Disable Timer0 1/16 sec. interrupt  
- SR12.3  
		1: Disable Timer0 1/32 sec. interrupt  

### SR14
Timer0 value.  
  
*READ:*
	Timer0 1/16 sec.  
  
*WRITE:*
	Any value clears Timer0
	
### SR15
  
*READ:*
- SR15.0 — ? (always 0)  
- SR15.1 — ? (always 0)  
- SR15.2 — ? (always 0)  
- SR15.3 — Set while erasing  
  
*WRITE:*
- SR15.0  
		1: 1-shot beep  
- SR15.1  
		1: Beep tone generator disable  
- SR15.2  
		1: Beep tone generator enable (4096Hz)  
- SR15.3  
		1: Erase SRAM starting with SA. After erasing SA = 0.  
	

## Stack
The stack consists of three 12-bit registers.

## Instruction Execution Time
The CPU is clocked at 32768Hz. All instructions, except for multi-nibbles, are executed in 8 clock cycles.  
For multi-nibbles instructions, the execution time increases in multiples of the number of processed nibbles.

*Example:*
```
	ADD RA0, RA1 ;8 cicles, 244.14us
	ADDM RA0, RB7 ;64 cicles, 1953.13us
```

## LCD Controller
