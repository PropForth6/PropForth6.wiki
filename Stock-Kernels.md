The "stock" propforth kernels are located in ./PropForth6/refResults/outputFiles/

These are being added to github as the automation is completed, but the should be more or less identical to the Propforth5.5 kernels.  Adjust your terminal program for baud rate, flow control and insert LF as discussed earlier.

The main stock kernel is the devKernel.  Use the spin or EEprom version depending on your loader.
* devKernel - optimized in assembler. include standard developer routine words (sc, words, build?, formatting)

Other kernels present are:
* StartKernel - the Propforth kernel generated in high level forth, slow but everything is in the dictionary
* optKernel - Propforth Optimized in assembler. Fast, includes NO development words. Smallest and fastest.
* mpOptKernel - Optimized kernel for pooled multiprocessor applications. 

Kernels to be added during this release cycle:
* EEpromKernel - includes support for upper 32k EEprom as storage
* SDKernel - support for boot from SD (partition 1 sys) and remainder of SD (partition 2 dev) as storage

The FPGA prop1 is also to be included, as additional steps for the same kernel, if hardware is present. 
