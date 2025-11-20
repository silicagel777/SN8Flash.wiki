## Dedicated adapters

### sonixflasher by ebastler

<p><img alt="sonixflasher by ebastler" src="https://github.com/user-attachments/assets/66c7671b-866c-40d0-a6b7-ea360bd26396" width=45% height=45%></p>

Notes:
- A CH343-based adapter with the SN8Flash connection circuit built-in!
- An [open-source project](https://github.com/ebastler/sonixflasher)
- The dongle is not available on online marketplaces (yet?). You'll have to order it from a PCB manufacturer like JLCPCB.

## Compatible adapters

### CH343-based adapter from WeAct Studio

<p><img alt="CH343 USB-UART dongle" src="https://github.com/user-attachments/assets/c379e423-2a96-4a97-a3b4-94443c203eca" width=40% height=40%></p>

Notes:
- You can buy it [on AliExpress](https://www.aliexpress.com/item/1005004399796277.html)
- There are clones of this adapter that come without the jumper between VIO and 3V3 or 5V pins. There will be no signal on RX/TX lines without this jumper, so be sure to attach one!

### Generic CH340E-based adapter
<p><img alt="CH343 USB-UART dongle" src="https://github.com/user-attachments/assets/06a06182-b656-4c2f-9f56-1df1a1535bf2" width=20% height=20%></p>

Notes:
- Available on AliExpress from many sellers, just search for "CH340E"
- The DTR pin is mislabeled: it is actually RTS
- Uses 5V signaling on RX/TX lines, might be bad for chips powered with 3.3V

### Generic FT232RL-based adapter

<p><img alt="FT232RL USB-UART dongle" src="https://github.com/user-attachments/assets/cc8134ff-7634-45bf-9d93-7c078570b4a1" width=35% height=35%></p>

Notes:
- Available on AliExpress from many sellers, just search for "FT232RL"
- Every FT232RL chip from China is counterfeit: you may encounter driver issues on Windows

### Generic FT2232HL-based adapter

<p><img alt="FT2232HL USB-UART dongle" src="https://github.com/user-attachments/assets/2aa5c28c-aa45-4133-b6da-995a10312133" width=35% height=35%></p>

Notes:
- Available in multiple forms on AliExpress, just search for "FT2232HL"
- Available as multiple open-source projects, for example:
  - http://dangerousprototypes.com/docs/FT2232_breakout_board
  - https://github.com/safarir/FT2232H-Type-C-Breakout
- Very useful adapter that can also act as a generic JTAG programmer, but FT2232HL chips are expensive


## Incompatible adapters

### Generic CP2102 adapter
<p><img alt="CH343 USB-UART dongle" src="https://github.com/user-attachments/assets/4d0d88a5-06bc-4c65-a260-cd9366b84e10" width=25% height=25%></p>

Notes:
- Available on AliExpress from many sellers
- The chip has no markings and is most likely a counterfeit
- The baud rate is off: looks like it doesn't support 750'000 baud properly
- Doesn't work with the usual "resistor between TX and RX" circuit, might work with something more sophisticated (add a diode?..)
- May work properly if you get a real CP2102 chip (or a better clone), but it is a lottery