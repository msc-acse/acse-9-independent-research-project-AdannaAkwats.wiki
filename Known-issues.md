**ValueError: operands could not be broadcast together with shapes (..,..) (..)**
If  you  are  trying  to  perform  multi-model  analysis,  the  error  is  most  likely  due  to  the different time period between the control and future run. It may also be that the `monthly` option is set incorrectly. 

**Number of histogram bins not equal to what was selected**
When choosing the number of bins as an integer, the number may not be exactly the same  as  what  you  set  as  the  argument,  the  NumPy  function  used  to  plot  histogram seems to do some sort of auto bin calculation. Alternatively,  if  one  of  the  estimators  is  chosen,  sometimes  the  number  of  bins  generated causes a memory error.   If this is the case,  the program reverts to plotting the histogram with about 10 bins. 

**Changes to dimension names when saving the output file**
the Python package xarray sometimes saves dimensions asdim_0 and dim_1 , not by the original dims names longitude/latitude

**Plot not displayed on Windows 10 (No display server found)**
In order to display plots in Windows (from the Ubuntu subsystem), you need to download Xming for Windows from https://sourceforge.net/projects/xming/. Then
1.  Start XLaunch
2.  Select Multiple Windows
3.  Set Display number to 0 
4.  Click Next
5.  Select Start no client option
6.  Click Next
7.  Do not change anything in Specify Parameter settings, Click Next again.
8.  Save configuration - Click on this saved file to start set up XLaunch if you log out of your system.
Now that the connection is made, go to the linux cmd and type `export DISPLAY= : 0` 
Now running the code with plotting on should give a display.If you are running on a Linux terminal using ssh, then this web-page linked [here](http://laptops.eng.uci.edu/software-installation/using-linux/how-to-configure-xming-putty) gives the steps to connect to Xming when ssh-ing using putty.

**Permission error given when writing/finding file** 
If a permission error is thrown when writing/finding file, make sure there are no spaces within your file path.

**ValueError: Variable ’..’ has multiple fill values**
This is a problem with the Python package xarray. You will need to remove the ’missingvalue’ attribute in the data file since xarray fails when both fill and missing value are set.

**Processes when running in parallel unable to transfer data**
The code is parallelised between ensemble data. So each processor does work for a single ensemble. This means that if the data is too big, then transferring data between processes can become an issue. This can lead to the code throwing amultiprocess.poolmemory error, or the code may stay in a hanged state - and take a very long time to load.

**AttributeError: attributes of masked are not writeable**
If this error is thrown: *AttributeError:  attributes of masked are not writeable*, then the sample/grid point or mask has values of all NaNs.  A new point or mask regions that is not encompassed just of NaNs needs to be chosen.
