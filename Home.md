# Beamshape Simulations for MeerKAT
## Beamshape using CASA and simms
Follow details from wiki page [Uses CASA, makems and simms](https://github.com/rubyvanrooyen/simulateBeamShape/wiki/Uses-CASA,-makems-and-simms)
- Do most work using a helper bash script  
`./mkat_with_simms_and_casa.sh -s mkat`  
- For the moment the last section needs CASA (will be updated later to be direct part of the script)  
CASA instructions will be printed to screen (example)  
_Run CASA to simulate beam_  
`casa --log2term`  
`clean(vis='mkat.MS',niter=0, imagename='mkat')`  
`imview(raster={'file': 'mkat.psf', 'colormap': 'Misc. 1: Isophotes', 'scaling': -1}, out='mkat_psf.png')`
![mkat_psf.png](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_psf.png)

### Quick look at the UV-coverage
- `git clone git@github.com:SpheMakh/pyxis.git`
- `cd pyxis/`
- `pip install .`
- `pyxis mkat.MS ms.plot_uvcov`
![pyxis_mkat_uv_coverage](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/pyxis_mkat_uv_coverage.png)

## Beamshape at various angles (Griffin production)
Basic equations from Thompson (Chap 4) and Oleg's Fundamentals course  
https://github.com/ratt-ru/ratt-interferometry-course/issues/2  
http://nbviewer.ipython.org/github/ratt-ru/ratt-interferometry-course/blob/master/ipython-notebooks/aperture-synthesis.ipynb  

`python uv_coverage.py --sub mkat --dec -60 -v`
![](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_uv_coverage_-60.png)
![](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_natural_weighting_-60.png)
![](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_tapered_gaussian_weighting_-60.png)

`python uv_coverage.py --sub mkat --dec 30 -v`
![](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_uv_coverage_30.png)
![](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_natural_weighting_30.png)
![](https://github.com/rubyvanrooyen/simulateBeamShape/blob/master/output/mkat_tapered_gaussian_weighting_30.png)
