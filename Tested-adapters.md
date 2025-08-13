## Tested adapters

### CH343-based adapter from WeAct Studio

<p><img alt="CH343 USB-UART dongle" src="https://github.com/user-attachments/assets/c379e423-2a96-4a97-a3b4-94443c203eca" width=40% height=40%></p>

Notes:
- You can buy it [on AliExpress](https://www.aliexpress.com/item/1005004399796277.html)
- There are clones of this adapter that come without the jumper between VIO and 3 or 5V pins. There will be no signal on RX/TX lines without this jumper, so be sure to attach one!

### CH340E-based adapter
<p><img alt="CH340E USB-UART dongle" src="https://github.com/user-attachments/assets/06a06182-b656-4c2f-9f56-1df1a1535bf2" width=20% height=20%></p>

Notes:
- Available on AliExpress from many sellers, just search for "CH340E"
- The DTR pin is mislabeled: it is actually RTS

### FT2232HL-based adapter
<p><img alt="FT2232HL USB-UART dongle" src="https://github.com/user-attachments/assets/0f5881cb-6e5a-44ab-9087-1fbd7c2c7eab" width=20% height=20%></p>

- 


## Incompatible adapters

### CP2102 adapter
<p><img alt="CP2102 USB-UART dongle" src="https://github.com/user-attachments/assets/4d0d88a5-06bc-4c65-a260-cd9366b84e10" width=25% height=25%></p>

Notes:
- Available on AliExpress from many sellers
- Most likely comes with a counterfeit chip
- The baud rate is a bit off: looks like it doesn't support 750'000 baud properly
- Doesn't seem to work with the usual "resistor between TX and RX" circuit, might work with something more sophisticated (add a diode?..)