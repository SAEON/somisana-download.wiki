We have a command line function for downloading 'GFS 0.25 Degree Hourly' analysis and forecast data from their [nomads server](https://nomads.ncep.noaa.gov/). By default we download all the atmospheric variables needed to run an ocean model

```sh
# to get help with the download_gfs_atm function you can do
python <your-code-dir>/somisana-download/cli.py download_gfs_atm -h
# and here's an example of how you could call the function
python <your-code-dir>/somisana-download/cli.py download_gfs_atm \
                --domain $extents \
                --run_date "${run_date}"\
                --hdays 5 \
                --fdays 5 \
                --outputDir <your-directory>
```

The GFS download step above gives us a bunch of `.grb` files - one for each hourly time-step. Don't worry about files which can't be downloaded after the `f120.grb` - after 120 forecast hours (5 days), the data are available as 3 hourly intervals, not hourly, so we don't expect data for `f121.grb`, `f122.grb`,`f124.grb` etc. 

We have a `cli.py` function which creates netCDF files which can be read directly using CROCO's `ONLINE` cpp key (i.e. the atmospheric data are interpolated onto our CROCO grid during the run): 

```sh
python $my_repo_dir/cli.py \
       reformat_gfs_atm \
      --gfsDir . \
      --outputDir ./for_croco \
      --Yorig 2000 # assuming you're using a Yorig of 2000
```

You should now see some files created in the `/home/$USER/test_forecast/downloaded_data/GFS/for_croco` directory - these are what we will use as surface input for our croco simulation.