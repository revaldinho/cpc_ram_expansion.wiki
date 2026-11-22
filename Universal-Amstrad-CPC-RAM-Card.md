<img src="https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_UNIVERSAL_RAM512K.jpg" alt="Universal 512K RAM Card Photo" width=350> 

<img src="https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_1MB_RAM.jpg" alt="1 MB Universal RAM Card Photo" width=350> 

The Universal Amstrad CPC RAM Card is available in two versions, providing either a 512KByte RAM expansion or a full 1MByte.

The card is suitable for all Amstrad CPC computers, and when used on an older CPC464 or 664 is able to provide full 6128 compatibility as well as the more usual DK'Tronics mode of operation.

DIP switches are used to select three different main modes of operation
- 6128 and Plus machines (*)
- 464/664 DK'Tronics compatible mode
- 464/664 Amstrad C3 (FutureOS) compatible mode

For 464/664 computers, these cards provides full DK'Tronics compatibility in common with other expansions. To achieve this, the universal cards have to backdrive the electrical signals (as the DK'Tronics cards did) in order to write protect CPC RAM when writing to the expansion RAM. 

The unique feature of these cards compared with other CPC464/664 cards is that is they are able to mimic the CPC6128's video mode 'C3' operation. No other cards, including the original DK'Tronics cards, are able to do this. This allows CPC464/664's expanded with these universal cards to be able to run FutureOS and other software which depend on this mode - something which was previously possible only with actual 6128s.

(A third board is included in the repository which is a reimplmentation of the 1MB card using a larger PLCC84 packaged CPLD. This board is not a recommended build, since the XC9572PC84 and XC95108PC84 parts are more difficult and expensive to get hold of these days. This board provides the same functionality as the PLCC44 version but it provides some more flexibility for experimenting with addressing modes - the PLCC84 device has sufficient pins to import all CPC address pins -  and makes provision for an 8 bit IO port for controlling peripherals. The PLCC84 version also has some experimental code for providing full CPC Plus compatiblity, but this is currently untested.)

Full documentation for the 512KByte card is included in the [release notes for the CPLD firmware.](https://github.com/revaldinho/cpc_ram_expansion/blob/master/cpc_ram_expansion/releases/rc-6-fighter/CPCUniversal512KRamExpansionRC6FighterRelNotes.pdf).

A more comprehensive [User Manual and Technical Documentation](https://github.com/revaldinho/cpc_ram_expansion/blob/master/cpc_ram_expansion1mb/doc/Revaldinho%20Universal%201MByte%20RAM%20Card%20User%20Guide%20and%20Technical%20Documentation.pdf) document is provided for the 1MByte card.


## DK'Tronics Compatibility

The boards are fully compatible with the DK'Tronics/Amstrad bank switching schemes described in the [DK'Tronics Peripheral Technical Manual](http://www.cpcwiki.eu/imgs/8/83/DK%27Tronics_Peripheral_-_Technical_Manual_%28Edition_1%29.pdf).

## CPC Plus compatibility

(*) These cards are fully compatible with the CPC Plus machines when running standard CPC software. When running software which takes advantage of the new Plus hardware features, compatibility is limited to software which disables the RAM expansion before remapping the ASIC register bank into the memory map area at 0x400-0x7FFF. If the software doesn't do this then writes to the register bank also go to expansion RAM and reads from both will clash.

## Notes on the latest RC-4-Delta (1MB) and RC-8-Hawk (512KB) Releases

In the latest release the CPLD logic has been simplified so that the cards supports fewer modes and use only a subset of the DIP switches to select between them.

### Universal 1MB Card (RC-4-Delta release)

The card supports just two modes now

| DIP1 | DIP2 | DIP3 | DIP4 | Mode  |
|--|--|--|--|--|
| 0 | X | X | X | 6128 Mode |
| 1 | X | X | X | 464/664 Mode |

In CPC6128 mode the full 1MB of RAM is available to the user.

In CPC464 mode the card operates in full shadow mode, reserving 64KB for shadow operation and providing 960KB for the user.

Moving to this simpler scheme has been done to make a single source file compile for both XC9536 and XC9572 CPLDs. These CPLDs are long since discontinued, so having compatibility with both just improves the chances (and cost) of getting hold of any.

Long term testing has shown no advantage in using partial shadow over full shadow mode. Similarly, dropping the original dk'Tronics mode, which made more RAM available at the expense of a not 100% compatible 'C3' mode, is no great loss as dk'Tronics own original software (bank manager and Silicon Disk) only supported 512KB RAM. All software runs fine in the full shadow mode.

### Universal 512KB Card (RC-8-Hawk Release)

The card supports the following modes 

| DIP1 | DIP2 | DIP3 | DIP4 | Mode  |
|--|--|--|--|--|
| 0 | 0 | X | X | 6128 Mode |
| 1 | 0 | X | X | 464/664 DK'Tronics Mode |
| 0 | 1 | X | X | 464/664 Full Shadow Mode (low shadow bank) |
| 1 | 1 | X | X | 464/664 Full Shadow Mode (high shadow bank) |

Again, CPC6128 mode provides the full 512KB with no restrictions.

On the CPC464, some software may also require a full 512KB, or at least may need access to RAM in one or both of the banks which can be reserved for shadow RAM. The 1MB card has no problem supporting this, but on the smaller card the only way to do so is to continue with support for the DK'Tronics mode.

The card still supports full shadow mode for the CPC464 and the user can select whether the shadow bank is taken from high or low in the memory map. For most software it won't matter but, for example, Dk'Tronics silicon disk software expects to find RAM in banks 0x04-0x07 and their Bank Manager software expects it in 0x00-0x03. 

## Construction Notes

The logic for the 512KB card fits comfortably in an XC9536PC44 CPLD and this is the recommended choice.

The logic for the 1MB card can fit in an XC9536PC44 if some of the features are disabled (see the `define statements in the code), but really requires the larger XC9572PC44 to retain all features and work reliably in all modes on the older 464/664 computers.


## Current Status

Both RAM Cards have been available for some time, the firmware is fully tested and good for all applications as described in the release notes. 

## License

All programs and data files in this project are made available under the terms of the [GNU General Public License v3](https://github.com/revaldinho/cpc_ram_expansion/blob/master/LICENSE).
