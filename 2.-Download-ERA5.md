For ERA5, we use the tools provided with the standard croco-tools, but we've edited the scripts to handle the update in ERA5 download protocol and file format which was rolled out in late 2024. The easiest approach would be to copy the files to where you want to download ERA5 data:

```sh
cp -r <your-repo-dir>/somisana-download/download_tools/ERA5 <your-download-dir>
cd <your-download-dir>/ERA5 
```

Edit the `era5_crocotools_param.py` file appropriately, and then download the data:
 
```sh
conda activate download
python ERA5_request.py
```

If you are intending on using the ERA5 data to force a CROCO configuration you need to reformat the data into files CROCO can read:

```sh
python ERA5_convert.py
```
