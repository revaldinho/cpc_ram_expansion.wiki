# The 'Universal' CPC464/664/6128 RAM Expansion Card

<img src="https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_UNIVERSAL_RAM512K.jpg" alt="Universal RAM Card Photo" width=800> 

The universal card provides a full 512K RAM expansion for all Amstrad CPC Computers.

DIP switches are used to select three different main modes of operation
- 6128 and plus machines
- 464/664 DK'Tronics compatible mode
- 464/664 Amstrad C3 (FutureOS) compatible mode

In 6128 mode the card behaves the same as the Old School Card. For 6128 users I recommend the Old School card instead because that requires much less power and is more tolerant of voltage drop on dirty edge connectors than this (and other) CPLD based cards.

For 464/664 computers, this card provides full DK'Tronics compatibility in common with other expansions. To achieve this, the universal card has to backdrive the electrical signals (as the DK'Tronics cards did) in order to write protect CPC RAM when writing to the expansion RAM. 

The unique feature of this card compared with all other CPC464/664 cards is that is it able to mimic the CPC6128's video mode 'C3' operation. No other card, including the original DK'Tronics cards, are able to do this. This allows CPC464/664's expanded with this universal card to be able to run FutureOS and other software which depend on this mode - something which was previously possible only with actual 6128s.

Full documentation for this card is included in the [release notes for the CPLD firmware.](https://github.com/revaldinho/cpc_ram_expansion/blob/master/cpc_ram_expansion/releases/rc-5-elephant/CPC_Universal_512K_Ram_Expansion_RC-5-Elephant_Release_Notes.pdf).
