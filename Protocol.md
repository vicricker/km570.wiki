# Protocol

First, I'm a noob with USB.  I'm capturing with Wireshark and exporting as JSON. I wrote a quick hack to dump the USB payloads, I'll call them packets, out as hex. I make a change in the Windows software, capture the traffic, then make a small change, and compare the captures to see what changed.

The first several bytes, probably eight, identify the purpose of the packet. Usually only the first few bytes are significant.  Trailing zeros are elided for simplicity.

When the software talks to the keyboard, it does so in what I'll call a transaction.  The transaction is introduced by 0x070d00, and committed by 0x070d01. Intermediate settings changes appear to take effect immediately, but it seems that they have to be committed to be saved to NVRAM.

## Some general observations:
070201 Seems to be common, and contains various settings
* @08 Polling Rate (1=125Hz, 8=1000Hz)
* @0b Brightness from lighting tab (0-5?)
* @62 Timer Key Wait value
* @66 LED Sleep Wait value
* @6a Disable lighting (1=disable, 0=enable)
* The software seems to redundantly send this twice, but at different points within the transaction.  It's not clear if that's necessary, a bug, or the result of mysterious forces that aren't apparent.

## Setting static colors to the keys
* 070201 @6a = 0 to disable effect
* 070901{color} (0-2=R,G,B) Maps of red, green, and blue values for the keys.

## Setting the Wave effect
* 070a1b00 @08 Wave Effect name
* 070a1b01 @08 Wave Effect notes (Oddly, the Windows software does not allow spaces here)
* 070a1b02 @08 Wave Effect parameters
  * @00 Unknown
  * @01 Duration
  * @02 Direction (up=0, down=1, left=2, right=3)
  * @03 Number of colors in the gradient
  * @04 Array of gradient entries in the form of 3 bytes of  color as RRGGBB, one byte brightness (0-64), one byte for the gradient position (0-64?) 
