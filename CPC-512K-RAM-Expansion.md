# Amstrad CPC 512K RAM Expansion Cards

This is a small project which contains two different implementations of a DK'Tronics compatible 512K Byte RAM expansion card for the Amstrad CPC computers:

  1. [A 512KByte RAM card for CPC6128 and Plus computers, built from all TTL Components](https://github.com/revaldinho/cpc_ram_expansion/wiki/'Old-School'-CPC6128-512K-RAM-Expansion-Card)
  2. A Xilinx XC9572/36 CPLD based board compatible with all CPC machines 

Both cards have been built and tested thoroughly with a number of different CPC computers, motherboard types, gate array versions, CPU versions and CRTC types.


## The 'Universal' CPC464/664/6128 RAM Expansion Card

The universal card provides a full 512K RAM expansion for all Amstrad CPC Computers.

Operation with the 6128 is exactly the same, as described above with the Old School Card.

For 464/664 computers, the universal card has to backdrive the electrical signals (as the DK'Tronics cards did) in order to write protect CPC RAM when writing to the expansion RAM. In this way full DK'Tronics compatibility is achieved.

The unique feature of this card compared with all other CPC464/664 cards is that is it able to mimic the CPC6128's video mode 'C3' operation. No other card, including the original DK'Tronics cards, are able to do this. This allows CPC464/664's expanded with this universal card to be able to run FutureOS and other software which depend on this mode - something which was previously possible only with actual 6128s.

Full documentation for this card is included in the [release notes for the CPLD firmware.](https://github.com/revaldinho/cpc_ram_expansion/blob/master/cpc_ram_expansion/releases/rc-5-elephant/CPC_Universal_512K_Ram_Expansion_RC-5-Elephant_Release_Notes.pdf).



## Images

<img src="https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_512K_RAM_SN74_Eagle_top_v2.01.png" alt="V2.01 PCB Image from Eagle" width="800">
<img src="https://github.com/revaldinho/cpc_ram_expansion/blob/master/img/CPC_512K_RAM_SN74_top_v2.01.png" alt="V2.01 PCB Image" width="800">