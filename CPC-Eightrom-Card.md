This project is a ROM expansion board for the Amstrad CPC computers which is built entirely from 74 Series logic - no CPLDs or GALs or PALs to program here. 

Although only 4 sockets are provided each can be filled with a 'double size' ROM to provide the equivalent of 8 classic 16KByte Amstrad ROMs.

The board will co-exist with other ROM cards and uses DIP switches to enable or disable ROMs individually and to select how the ROMs on the card will be numbered to avoid clashes with other cards.

# ROM Sockets

Each ROM socket can take 

  * a 2764 8K EPROM
  * a 27128 16K EPROM (the classic AMSTRAD ROM size)
  * a 28C256 32K EEPROM
  * a 27256 32K EPROM


# Board Options

## ROM selection

ROM selection is controlled by the 8 switches of DIP A (marked on the board).

  DIP Switch  | ON    
  --- | ---------------------
  1 | enable lower ROM SKT01
  2 | enable upper ROM SKT01
  3 | enable lower ROM SKT23    
  4 | enable upper ROM SKT23
  5 | enable lower ROM SKT45    
  6 | enable upper ROM SKT45
  7 | enable lower ROM SKT67   
  8 | enable upper ROM SKT67

When using a 2764 or 27128 on any socket, the ROM selection switch (see below) can be set to select either the upper or lower ROM for that socket, but not both. 

## ROM Type Selection

The second set of 4 DIP switches (DIP B) controls the type of ROM in each socket

  DIP Switch  | OFF  | ON  | Socket   
  --- | -----------|------|----------
   1  |  EPROM | EEPROM | Skt01
   2  |  EPROM | EEPROM | Skt23
   3  |  EPROM | EEPROM | Skt45
   4  |  EPROM | EEPROM | Skt67

## Bank Selection

Finally, slightly below DIP B is a three pin jumper to select the ROM bank to be used.

With the jumper closed in the upper position, the ROMs will be assigned to the logical slots 8-15.

With the jumper closed in the lower position, the ROMs will be assigned to the logical slots 0-7.

Note that the CPC BASIC ROM occupies slot 0 on the motherboard, so this slot should normally be left open.

Also, if using the board with a CPC6128 or any machine with a DDI1 or other disk controller, then AMSDOS reserves the use of slot 7. 

There are no restrictions on use of slots 8-15.

## License

All programs and data files in this project are made available under the terms of the [GNU General Public License v3](https://github.com/revaldinho/cpc_ram_expansion/blob/master/LICENSE).

# Construction Notes

## Placement Diagram

All components are placed on the top side of the board according to the picture below.

<img src=https://github.com/revaldinho/cpc_ram_expansion/blob/master/cpc_eightrom/releases/v1.00/cpc_eightrom_placement_annotated.png width=800>

## Bill of Materials

