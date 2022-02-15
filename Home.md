## The Berkeley Model and Algorithm Prototyping Platform (MAPP)

__Berkeley MAPP__ is a [MATLAB](http://www.mathworks.com/products/matlab)-based platform for prototyping numerical models and simulation algorithms. MAPP also runs in [Octave](https://www.gnu.org/software/octave/).

MAPP eases the process of developing new device models and simulation algorithms, especially for those who do not have an extensive background in compact modelling or experience coding algorithms in simulators. Towards this end, MAPP features a MATLAB/Octave-based executable format, [ModSpec](https://doi.org/10.1109/ICCAD.2011.6105356), that makes it easy to describe new devices and to prototype them in simulation quickly and conveniently. A translator, [VAPP](https://github.com/jaijeet/VAPP/wiki), translates device models from [Verilog-A](https://en.wikipedia.org/wiki/Verilog-AMS) to ModSpec for use with MAPP.

Interconnections between devices can be specified using a MATLAB/Octave-based netlist description language similar to that of [SPICE](http://en.wikipedia.org/wiki/SPICE). MAPP features online help to help new users get started and to provide more advanced users information about internal structuring and available functions.

An overview of MAPP is available in [this paper](https://jaijeet.github.io/research/PDFs/2015-09--CICC-Wang-Aadithya-Wu-Yao-Roychowdhury--MAPP-invited.pdf); examples of its use for developing novel simulation tools are available [here](https://jaijeet.github.io/research/PDFs/2015-06--DAC-Wang-Roychowdhury--PHLOGON-design-tools.pdf) and [here](https://jaijeet.github.io/research/PDFs/2014-09-CICC-Wu-Roychowdhury-distortion-contributions-via-HBadj.pdf).

MAPP is meant for quick and convenient _prototyping_ in a MATLAB/Octave environment. As such, it is not optimized for design use in the same way that many commercial or open source simulators, such as [SPECTRE](http://www.cadence.com/products/cic/spectre_circuit/pages/default.aspx), [FastSPICE](http://www.mentor.com/products/ic_nanometer_design/analog-mixed-signal-verification/analog-fastspice-platform), [HSPICE](http://www.synopsys.com/Tools/Verification/AMSVerification/CircuitSimulation/HSPICE/Pages/default.aspx), [ADS](http://www.keysight.com/en/pc-1297113/advanced-design-system-ads?cc=US&lc=eng), [Xyce](https://xyce.sandia.gov/), [ngspice](http://ngspice.sourceforge.net/),   [QUCS](http://qucs.sourceforge.net/) and [Berkeley SPICE](http://embedded.eecs.berkeley.edu/pubs/downloads/spice/spice.html), are. MAPP is useful when the primary goal is to develop, debug or refine a new device model or simulation algorithm, or to learn  modelling/simulation concepts in a concrete, hands-on manner.


MAPP has been developed at Berkeley in [Jaijeet Roychowdhury](https://jaijeet.github.io)'s group as an open source project released under the [GPL](http://www.gnu.org/licenses/gpl-3.0.html) on github. (Alternative licensing models are also available, please email <jr@berkeley.edu> for details.)  MAPP development has been funded primarily by the [NSF NEEDS project](http://needs.nanohub.org) and has been informed by long-standing interactions with Sandia's [Xyce](https://xyce.sandia.gov/) group.

How to get MAPP:
* `git clone https://github.com/jaijeet/MAPP.git` (recommended); it should automatically check out and put you in the current release branch. Then follow the instructions in `0-README.` Note: this is best done in a Unix environment; it uses autoconf, make and other standard Unix tools to set up MAPP. On Windows, use [WSL](https://docs.microsoft.com/en-us/windows/wsl/about) (you'll need to install autotools and make before installing MAPP).
<!--
There are two ways you can get MAPP:
* download a ["pre-built snapshot" for this release](http://potol.eecs.berkeley.edu/~jr/downloads/MAPP-2017-02-15-release-936fe19c63bf22cd50399c5cba1de4f0c2a339fa-release-snapshot-2017-02-17-0715.tgz).
    * To set up and use MAPP: untar it somewhere (say under `/where/ever/`, ie, creating `/where/ever/MAPP-2017-02-15-release-936fe19c63bf22cd50399c5cba1de4f0c2a339fa/`), and follow the instructions in the file `00-READ-THIS-FIRST` within.
    * Note: the tarball contains soft links, extracting which correctly is important. On OSX and Windows, the default archive extraction tools typically mess these up, so try the following instead:
        * OSX: open a terminal and give the command `tar zxvf /var/tmp/MAPP-2017-02-15-release-936fe19c63bf22cd50399c5cba1de4f0c2a339fa-release-snapshot-2017-02-17-0715.tgz`
        * Windows: use 7zip to extract. Get 7zip  [here](http://www.7-zip.org/download.html).
-->
