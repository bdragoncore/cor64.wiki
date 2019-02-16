1. First thing is power on system

2. IPL from motherboard is loaded and executed, it reads the seed from CIC chip, and copies cart IPL into RSP DMEM

3. CPU jumps to code in RSP DMEM

4. begin of IPL 3 from cart rom

5. Initializes some registers on devices attached to memory bus

6. Invokes PI DMA to copy a chunk of cart rom into RDRAM

7. CPU jumps to code located in RDRAM

8. A CRC checksum is executed and produces a CRC of the data located in RDRAM

9. If CPU produces correct answer, CPU is allowed to finally jump to the PC address read from the cartridge header (entry point)