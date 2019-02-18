# CPC Expansion Backplane

This project is an expansion backplane for the Amstrad CPC computers.

There are two versions:

* V1.00 provides 3 Mother MX4 compatible box connectors, with a power jumper per slot
* V1.10 provides 4 Mother MX4 compatible box connectors, with a single power jumper for the whole card. It also adds a pass-through connector so that multiple boards can be daisy chained together using IDC ribbon cable to provide more slots.

The power jumpers select whether power will be taken from the CPC's +5V output or an external PSU plugged into a three pin header on the expansion board.

The backplane needs a ribbon cable to connect to either the edge connector of a CPC 464/664/6128 or the Centronics connector found on the 6128 and 464 plus machines.

## Building the CPC Expansion Card

PCBs are available from SeeedStudio via the [Seeed Gallery](https://www.seeedstudio.com/gallery-user.html?id=292951&user=richarde). 

Alternatively all Eagle .brd files and zipped archives of Gerbers are available in this repository's [ Releases Directory](https://github.com/revaldinho/cpc_ram_expansion/blob/master/cpc_backplane/releases) directory for you to have PCBs made wherever you choose.

## Bill of Materials

A complete Bill of Materials (BOM) is available at DigiKey (UK):

* [V1.00 BOM](http://www.digikey.co.uk/short/jb5jm2). 
* [V1.10 BOM](https://www.digikey.co.uk/short/p3d1b5).

You may of course source your parts anywhere but this is the reference BOM. Note that the DigiKey BOM includes a 50W edge connector, cable and IDC connector. If you have one of the Plus machines you will need to swap the 50W edge connector for a suitable Centronics-type connector.

## Component Placement

All components are placed on the top side of the board. Note the positions of the polarising keys on all sockets/plugs to be compatible with MX4 cards.

### V1.00 (3 Slot) Component Placement

<img src=https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_BACKPLANE_placement.png width=800>

### V1.10 (4 Slot) Component Placement

<img src=https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_BACKPLANE_v1.10_placement.png width=800>

## Gallery

<img src=https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_BACKPLANE_photo.jpg width=800>

Built V1.00 3 Slot Board
