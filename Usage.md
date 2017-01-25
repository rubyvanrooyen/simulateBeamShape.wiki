# Simulating MeerKAT Beamshape
## Simulating beamshape and UV-coverage using CASA, makems and simms.
Ruby van Rooyen & Maciej Serylak

### Requires
- [casa](http://casa.nrao.edu/casa_obtaining.shtml)
    - `cd bin/`
    - `./installCASA.sh -f casa-release-4.5.3-el6.tar.gz`
- [simms](https://github.com/SpheMakh/simms)
    - `pip install simms`
- makems and pyxis from [radio-astro](https://launchpad.net/~radio-astro/+archive/ubuntu/main)
    - Add the Radio-Astro Ubuntu PPA repository using the instruction provided in the description on: https://launchpad.net/~radio-astro/+archive/ubuntu/main
    - `sudo aptitude install makems`
    - `pip install pyxis`
- python libraries
astropy, matplotlib, numpy

### Software
Create an input file for simms.
This can be done for various predefined subarrays, or the whole MeerKAT array
To show predefined subarrays
python mkat_simms_setup.py --sub ?
Generate a detailed map of the selected subarray
python mkat_simms_setup.py --sub mkatcore --map -v



git clone git@github.com:SpheMakh/simms.git
cd simms/
pip install .


Usage
-----
select_subarray.py -- generating sets of antennas for subarrays (rerun until satisfied)

build_array.py -- script to show subarray and MeerKAT array layout
create_simms_inputfile.py -- autogen .cfg file used by simms
make_cfg.py -- generate measurement set to get ANTENNA table for configuration


Add the Radio-Astro Ubuntu PPA repository using the instruction provided in the description on:
https://launchpad.net/~radio-astro/+archive/ubuntu/main

apt-cache search makems
sudo apt-get install makems
git clone git@github.com:SpheMakh/simms.git
cd simms/
pip install .

Creating subarray
Source Code
https://github.com/rubyvanrooyen/katcomm/tree/master/Users/ruby/ar1_devel/subarrays 
Implementation
Show MeerKAT array layout
python build_array.py --mkat --ar2 -v -o




Show antenna configuration in subarray in relation to MeerKAT layout
python build_array.py --sub m64core -v
python build_array.py --sub ?
ar1, ar2, m32core, m32wide, m32gena1, m32gena0, m32genb0, m32genb1, m64core, m64full

Create an input file for simms
python create_simms_inputfile.py mkat
SIMMS output file written to mkat_antennas.enu

Display subarray
Creating a CASA antenna table
simms -T MeerKAT -n MeerKAT64.MS -t ascii -cs enu -l mkat_antennas -dec -30d42m48s -ra 0h0m0s -st 1 -dt 60 mkat_antennas.enu
mv MeerKAT64.MS/ANTENNA/ configurations/MeerKAT64_ANTENNAS
rm -rf MeerKAT64_ANTENNAS/

UV-coverage and PSF
Generate a configuration file
python make_cfg.py configurations/MeerKAT64_ANTENNAS --cfg mkat.cfg --msname MeerKAT.MS
Build CASA measurement set
Usage instructions
https://github.com/ratt-ru/ratt-interferometry-course/wiki/Simulations
Create an empty measurement set (MS) from a list of antenna positions for the observatory. Note makems requires these positions to be in CASA Table format
makems mkat.cfg
mv MeerKAT.MS_p0/ MeerKAT.MS/
UV coverage
pyxis MeerKAT.MS ms.plot_uvcov
 
PSF
/usr/local/bin/casapy --log2term
plotuv(vis='MeerKAT.MS',figfile='meerkat_uv.png')
clean(vis='MeerKAT.MS',niter=0, imagename='meerkat')
imview(raster={'file': 'meerkat.psf', 'colormap': 'Misc. 1: Isophotes', 'scaling': -1}, out='meerkat.png') 
imview(raster={'file': 'm64full.psf', 'colormap': 'Rainbow 3', 'scaling': -1, 'colorwedge': True},contour={'file': 'm64full.image'})





/usr/local/bin/casapy --log2term

plotuv(vis='MeerKAT.MS',figfile='meerkat_uv.png')
