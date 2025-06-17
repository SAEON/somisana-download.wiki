The [Copernicus Marine Data Store](https://data.marine.copernicus.eu/products) has a really nice command line interface for downloading data. We just have a few convenience functions for making specific download tasks a little more streamlined.

For example, if you'd like to download the daily averaged GLORYS ocean reanalysis data in monthly files, we have a `download_cmems_monthly` function which you can use to do that. You can call the function via our (see `cli.py` in the root directory of this repo). Here's how:

```sh
conda activate download
# to get help with the download_cmems_monthly function you can do
python <your-code-dir>/somisana-download/cli.py download_cmems_monthly -h
# and here's an example of how you could call the function
python <your-code-dir>/somisana-download/cli.py download_cmems_monthly \
                --usrname <your-copernicus-username> \
                --passwd <your-copernicus-password> \
                --dataset cmems_mod_glo_phy_my_0.083deg_P1D-m \
                --domain 11,23,-39,-25 \ # just enough to cover your domain
                --start_date '2002-07-01 00:00:00' \ # whatever you want
                --end_date '2002-10-01 00:00:00' \ # whatever you want
                --outputDir <your-output-dir>
```

This command will produce monthly files in the format YYYY_MM.nc and include data for all available variables and depths. You can also optionally specify the `--varList` and `--depths`




