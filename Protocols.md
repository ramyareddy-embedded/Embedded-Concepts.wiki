Welcome to the Embedded-Concepts wiki!
# UART
## Baudrate
Baudrate is the speed of data transfer in UART as there is no clock.
It is expressed in bitspersec(bps)
9600, 115200 are common baud rates.
Baud rate is the number of symbols transmitted per second.
In UART, one symbol typically carries one bit, therefore baud rate and bits per second (bps) are usually the same.
This baudrate should be conifgured same in both the devices or else, Data corruption will occcur.

## UART data frame.
The idle no data transfer state is the line being held high, In which the data transfer does not happens , and it says the system is active.
Each frame consist of a start bit, data bits(mostly 8), parity bit(optional) and a stop bit.
The start bit signals a receiver that a new character is coming, following which there will be data bit (5 to 8 bits) depending on the configuration,If a parity bit is configured, It would be placed after all the data bits. The stop bit is always logic HIGH and can be configured as 1, 1.5 or 2 stop bits depending on the UART configuration.
This stop bit signals the receiver that the character is completed.
The parity bit is used by the receiver for error detection.
UART transmits the Least Significant Bit (LSB) first followed by the remaining bits.

<img width="479" height="208" alt="image" src="https://github.com/user-attachments/assets/cc505268-f6b8-430a-9a1e-8e6d822ff4b9" />

We can congigure UART is 3 modes,
1 - Simplex - One way communication. In this there is no provision for the receiving device to send any information to the transmitter.
2 - Half Duplex - Two way commincation, But both the devices cannot communicate at the same time.
2 - Full Duplex - Communication can happen in both the directions at the same time.

## Advantages.
1. Only two wires are necessary.
2. No clock signal is necssary.
3. Provides error detection by parity bit.
4. cost and size is much lesser compared to parallel communication.

## Disadvantages
1. The size of the data frame is limited to 9bits.
2. Does not support multiple master or multiple slave.
3. Limited speed is one disadvantage, If few devices require high speed data transmission.

<img width="403" height="203" alt="image" src="https://github.com/user-attachments/assets/0ed22ae2-bf9e-4c97-8c7f-7a6935afe598" />
<img width="298" height="298" alt="image" src="https://github.com/user-attachments/assets/95c92402-7af4-42ce-80e8-32105ed4b19e" />


