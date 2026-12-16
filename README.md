# RP2040 Devboard

This is my custom RP2040 devboard for Hack Club Half Life week 5. I followed the guided devboard project and made my schematic and PCB in KiCad. The board has USB-C, an RP2040, flash memory, a 12 MHz crystal, an LDO and headers to get to the GPIO pins.

<img width="1916" height="929" alt="1" src="https://github.com/user-attachments/assets/b21a2a65-0c6e-4e79-b7ff-fa998fd5c0fd" />

<img width="829" height="848" alt="image" src="https://github.com/user-attachments/assets/3d9f400b-0d75-4ffa-8948-e1fd84c300e9" />


<img width="1205" height="856" alt="11" src="https://github.com/user-attachments/assets/b4fd1351-585d-419d-bcc5-202c9e839537" />


<img width="1919" height="1025" alt="31" src="https://github.com/user-attachments/assets/f7667b95-8ae9-4330-85b6-8989ad95e70d" />


## How it works

The RP2040 is the main chip on the board. It uses external flash memory to store the program and a 12 MHz crystal for its clock. USB-C brings power and the USB data connections onto the board. The LDO regulates the power for the 3.3V parts, and the headers bring the GPIO pins out so they can be used for other things.

## How I made it

i started by following the guide and building the schematic in KiCad. There was a lot of wiring to do for the USB-C, flash memory, crystal and all the GPIO headers. I also had to check the RP2040 datasheet and make sure the parts and footprints were right.

The PCB was the hardest part for me because there wasnt much space and the traces kept getting in the way of each other. I moved things around a lot and added vias to get the connections onto both layers. After routing I worked through the DRC errors one by one, cleaned up the silkscreen and exported the files for JLCPCB.

## Bill of Materials (BOM)


| Item | Qty | Supplier | Cost/item | Total Cost | Link |
| --- | ---: | --- | ---: | ---: | --- |
| 0.1uF Decoupling Capacitors (`CL05B104KO5NNNC` / `C1525`) | 55 | JLCPCB | $0.0031 | $0.1705 | https://lcsc.com/product-detail/C1525.html |
| C9,C12 (`1uF` - `CL05A105KA5NQNC` / `C52923`) | 10 | JLCPCB | $0.0058 | $0.0580 | https://lcsc.com/product-detail/C52923.html |
| C13,C14 (`10uF` - `CL10A106KP8NNNC` / `C19702`) | 10 | JLCPCB | $0.0233 | $0.2330 | https://lcsc.com/product-detail/C19702.html |
| C15,C16 (`33pF` - `0402CG330J500NT` / `C1562`) | 10 | JLCPCB | $0.0024 | $0.0240 | https://lcsc.com/product-detail/C1562.html |
| J1 (`USB_C_Receptacle` - `TYPE-C-31-M-12` / `C165948`) | 5 | JLCPCB | $0.1869 | $0.9345 | https://lcsc.com/product-detail/C165948.html |
| R1,R2 (`5.1K` - `0402WGF5101TCE` / `C25905`) | 10 | JLCPCB | $0.0023 | $0.0230 | https://lcsc.com/product-detail/C25905.html |
| R3,R4 (`27` - `0402WGF270JTCE` / `C25100`) | 22 | JLCPCB | $0.0012 | $0.0264 | https://lcsc.com/product-detail/C25100.html |
| R5,R6 (`1K` - `0402WGF1001TCE` / `C11702`) | 10 | JLCPCB | $0.0013 | $0.0130 | https://lcsc.com/product-detail/C11702.html |
| R7 (`10K` - `0402WGF1002TCE` / `C25744`) | 5 | JLCPCB | $0.0028 | $0.0140 | https://lcsc.com/product-detail/C25744.html |
| SW1 (`SW_Push` - `TS-1088-AR02016` / `C720477`) | 5 | JLCPCB | $0.0516 | $0.2580 | https://lcsc.com/product-detail/C720477.html |
| U1 (`MCP1700x-330xxTT` - `MCP1700T-3302E/TT` / `C39051`) | 5 | JLCPCB | $0.4386 | $2.1930 | https://lcsc.com/product-detail/C39051.html |
| U2 (`RP2040` / `C2040`) | 5 | JLCPCB | $1.0865 | $5.4325 | https://lcsc.com/product-detail/C2040.html |
| U3 (`W25Q16JVUXIQTR` - `W25Q16JVUXIQ` / `C2843335`) | 5 | JLCPCB | $1.5725 | $7.8625 | https://lcsc.com/product-detail/C2843335.html |
| Y1 (`12MHz` - `X322512MSB4SI` / `C9002`) | 5 | JLCPCB | $0.0954 | $0.4770 | https://lcsc.com/product-detail/C9002.html |
| Production and assembly of RP2040 (PCB fab & SMT fees, excl. parts above) | 1 | JLCPCB | $40.5606 | $40.5606 | https://jlcpcb.com/ |
| Shipping estimate | 1 | JLCPCB | $23.27 | $23.27 | https://jlcpcb.com/ |
| Customs duties & taxes | 1 | JLCPCB | $31.18 | $31.18 | https://jlcpcb.com/ |
| **Grand Total** | | | | **$112.73** | |

* **Components subtotal:** `$17.7194` (`~$17.72`)
* **JLCPCB merchandise total (parts + assembly):** `$58.28` (`$17.7194 + $40.5606`)
* **Shipping & taxes:** `$54.45` (`$23.27 + $31.18`)
* **Grand Total:** **`$112.73`**

I DID NOT INCLUDE THE LED COST OR IN THE PRODUCTION FILES BECAUSE ITS A THT COMPONENTS WICH YOU CAN ADD AFTER PRODUCTION AND ALSO BECAUSE IT'S AN OPTIONAL. 
Ps. Don't worry i didn't forgot about a resistor to avoid burning the led (WICH IS ALSO THT SO NOT INCLUDED IN THE COST OR PRODUCTION COST SO TO BE ADDED AFTER PRODUCTION IF YOU WANT) (I reccomend 220 ohms)

## Project files

- [Hardware](Hardware/) - KiCad schematic, PCB layout and project files
- [FabricationFiles](FabricationFiles/) - files exported for PCB manufacturing
- [BOM.csv](BOM.csv) - project cost and parts list
- [JOURNAL.md](JOURNAL.md) - my work notes while making the board

## Guide

I followed the [Hack Club Blueprint RP2040 Devboard guide](https://blueprint.hackclub.com/starter-projects/devboard).
