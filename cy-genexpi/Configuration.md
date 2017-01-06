# CyGenexpi Configuration

Genexpi requires an OpenCL device to run. However, OpenCL runs on all recent processors and graphics cards so it should not be a problem.  
To check that your computer has an OpenCL device or choose which device to use for computation,
 open ```Apps -> Genexpi -> Configure```.

[[img/configuration-menu.png]]

This displays a configuration dialog. The same dialog is also shown if you use CyGenexpi for the first time and have not configured it yet.

[[img/configuration-dialog.png]] 

Here, you can choose which device to use for computation. The best devices to use with CyGenexpi are (in the following order):

  1. A dedicated graphics card (GPU) for computing (not connected to a display)
  2. A Xeon Phi card
  3. Your processor (CPU)
  4. A GPU connected to a display

While GPUs will run Genexpi the fastest, 
using a GPU connected to a display is discouraged as it interferes with the operating system (OS) and may cause your computer to freeze and/or the computations
to be reset by the operating system.
If you really want to use a GPU connected to a display, check "Prevent full occupation", which tries to keep the GPU available to the OS at the cost of reduced performance.
On Windows, you may instead disable (TDR - Timeout detection and recovery)[https://msdn.microsoft.com/en-us/library/windows/hardware/ff569918(v=vs.85).aspx] (expert only). 

If the list is empty or you do not see the hardware you want to use:
  * For GPUs, try updating your device driver
  * For CPUs (the usual processors), you need to install specific drivers. As of 2016-10-10, drivers for Intel CPUs can be downloaded at http://software.intel.com/en-us/articles/opencl-drivers - look for “runtime-only”. AMD’s drivers can be found at http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx.

Cytoscape may need to be restarted to "see" a new OpenCL device.

## Testing the device & troubleshooting

Once you click OK in the configuration dialog, CyGenexpi will run a small computation to test whether the selected device works.
If the test or any computation with Genexpi reports an error, here are some options to help you:

### I got an error that says "Could not find OpenCL.dll"

**Treatment:** Make sure your OS directory containing OpenCL.dll is listed in the 
value of the Java system property `java.library.path` 
(OpenCL.dll can usually be found in `%windir\SysWOW64%` or `%windir%\system32`).
You can modify `java.library.path` by adding a line of the form 
`-Djava.library.path=path1;path2` to the `Cytoscape.vmoptions` file.
`Cytoscape.vmoptions` can be found in the Cytoscape installation directory.

### Any other error message

While we have registered some issues with running on certain GPUs, the CPU platforms are very reliable. 
If your device does not work, always try to install the latest OpenCL drivers for your CPU and use a CPU device.

As of 2017-01-06, drivers for Intel CPUs can be downloaded at 
[https://software.intel.com/en-us/articles/opencl-drivers#latest_CPU_runtime](https://software.intel.com/en-us/articles/opencl-drivers#latest_CPU_runtime) - 
look for "runtime-only". AMD's drivers can be found at [http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx](http://support.amd.com/en-us/kb-articles/Pages/OpenCL2-Driver.aspx).


### My problem is still not resolved
Don't be shy and ask for help in the 
[Cytoscape helpdesk mailing list](https://groups.google.com/forum/#!forum/cytoscape-helpdesk)
