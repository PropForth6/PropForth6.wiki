Parallax released P8X32A as definitions for FPGA.  The BE-Micro board is inexpensive.

Sal edited the stock P8X32A to remove features unused by Propforth to conserve resources.  This includes anything propforth does not normally use, for example the video generators, extra timers, and some less common assembler functions.  The result is we can now make custom P8X32A configurations with more cores (stock config should have 16) and more memory (stock config should have NNN per cog and 128k hub ram).

While this may not be attractive or cost effective for ALL solutions, this definitely is attractive where we need more cogs and more Hub RAM. Particularly where an application needs lots of bit-banging rather than video generation. 

The FPGA prop configurations are to be included in the automated  build and test standard configuration as an option.

