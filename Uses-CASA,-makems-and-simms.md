# Simulating Beamshape for MeerKAT core antennas
## Simulating beamshape and UV-coverage  
Ruby van Rooyen & Maciej Serylak

### Requires
- [casa](http://casa.nrao.edu/casa_obtaining.shtml)
    - `cd bin/`
    - `./installCASA.sh -f casa-release-4.5.3-el6.tar.gz`
- [simms](https://github.com/SpheMakh/simms)
    - `pip install simms`
- makems and pyxis from [radio-astro](https://launchpad.net/~radio-astro/+archive/ubuntu/main)  
Add the Radio-Astro Ubuntu PPA repository using the instruction provided in the description on: https://launchpad.net/~radio-astro/+archive/ubuntu/main
    - `sudo aptitude install makems`
- python libraries: astropy, matplotlib, numpy

### Software
#### Create an input file for simms.  
This can be done for various predefined subarrays, or the whole MeerKAT array.
- The default is to create a file for the entire MeerKAT (mkat) array  
    `python mkat_simms_setup.py`  
    _Output simms file: **mkat_antennas.enu**_
- To select another subarray, use the --sub option
    - To show predefined subarrays  
        `python mkat_simms_setup.py --sub ?`  
        _Known subarray configurations:_  
	    _ar1, ar2, mkatcore, mkat_
    - Create subarray input file for simms  
        `python mkat_simms_setup.py --sub mkatcore`
![SimpleSubArray.png](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/SimpleSubArray.png)
    - Additionally generate a detailed map of the selected subarray  
        `python mkat_simms_setup.py --sub mkatcore --map -v`
![SubArrayLayout.png](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/SubArrayLayout.png)
    _Output simms file: **mkatcore_antennas.enu**_

#### Creating a CASA antenna table
`simms -T MeerKAT -n MeerKAT.MS -t ascii -cs enu -l mkat_antennas -dec -30d42m48s -ra 0h0m0s -st 1 -dt 60 mkatcore_antennas.enu`  
_Create CASA measurement set **MeerKAT.MS**_
#### Generate a configuration file
`python make_cfg.py MeerKAT.MS/ANTENNA/ --cfg mkat.cfg --msname MeerKAT.MS`  
_Output config file **mkat.cfg**_
#### Build CASA measurement set
Create an empty measurement set (MS) from a list of antenna positions for the observatory. Note makems requires these positions to be in CASA Table format  
https://github.com/ratt-ru/ratt-interferometry-course/wiki/Simulations  
- `makems mkat.cfg`
- `mv MeerKAT.MS_p0/ MeerKAT.MS/`

#### PSF and UV-coverage
- `casa --log2term`
- `plotuv(vis='MeerKAT.MS',figfile='meerkat_uv.png')`
![meerkat_uv_fld0.png](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/meerkat_uv_fld0.png)
- `clean(vis='MeerKAT.MS',niter=0, imagename='meerkat')`
- `imview(raster={'file': 'meerkat.psf', 'colormap': 'Misc. 1: Isophotes', 'scaling': -1}, out='meerkat_psf.png')`
![meerkat_psf.png](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/meerkat_psf.png)
- `imview(raster={'file': 'meerkat.psf', 'colormap': 'Rainbow 3', 'scaling': -1, 'colorwedge': True},contour={'file': 'meerkat.image'}, out='meerkatcontour.png')`
![meerkatcontour.png](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/meerkatcontour.png)
