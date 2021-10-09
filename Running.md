From the top Threadneedle directory on the command line, the build script will compile and run Threadneedle, and the run script will run without compiling. Both take additional command line options as follows:

* ./build           Build and run Threadneedle
* ./build --cl      Provide command line interface to threadneedle
* ./build --cl -b=configs/stock_5-5.batch                        Run with a batch file
* ./build --charts --cl ---b=configs/stock_5-5.batch             Run with a batch file, showing command line interface and charts