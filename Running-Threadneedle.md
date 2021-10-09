From the top Threadneedle directory using the command line, the build script will compile and run Threadneedle, and the run script will run without compiling. Both take additional command line options as follows:

* Build and run Threadneedle
    * ./build 
* Run with command line
    * ./build --cl      
* Run the supplied batch file and drop into command line
    * ./build --cl -b=configs/stock_5-5.batch                     
*  Run with a batch file, showing command line interface and charts
    * ./build --charts --cl ---b=configs/stock_5-5.batch            