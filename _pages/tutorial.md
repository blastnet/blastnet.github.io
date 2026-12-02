---
layout: single
title: "Tutorials"
excerpt: "Tutorials for accessing data"
permalink: /tutorial
toc: true
---

Tutorials for accessing data.

## Quick-start

[Click here](https://github.com/blastnet/kaggle_tutorials) for a complete repo of Kaggle tutorials for the BLASTNet datasets.

### Browsing Data

[Click here](https://www.kaggle.com/code/waitongchung/smallhit-browsedata) for a quick-start tutorial on browsing BLASTNet data. **Make sure to click "Copy & Edit"** to run the code on Kaggle's cloud computing platform. This is the quickest way to interact with our datasets.


### Training and Testing ML Models

[Click here](https://www.kaggle.com/code/waitongchung/smallhit-tfmultigpu) when you're ready train on multi-GPUs with TensorFlow. **Make sure to click "Copy & Edit"** to run the code on Kaggle's cloud computing platform.


### Using your own workstation

[Click here](https://colab.research.google.com/drive/1_dk1IPQsOK-Dxq9VYSci4lB_LOyVCb5c?usp=sharing) for a Google Colab quick-start tutorial on how to use Kaggle, as well as reading and writing basic data formats from BLASTNet. This is useful when you want to use your own workstation with BLASTNet.

<!-- ___ -->


<!-- # Misc Tutorials
* [Kaggle Command Line API (How to download and contribute data?)](#kaggle-command-line-api)
* [SZ2 Lossy Compression (How to compress and decompress data?)](#sz2-lossy-compression) -->
<!-- * [BLASTNet Data Formats (How to read and write data?)](#blastnet-data-formats) -->

<!-- ___ -->


## Kaggle Command Line API

In BLASTNet, we share our data with [Kaggle](https://www.kaggle.com/). Kaggle has released a terminal interface that lets you upload and download data in method suited for most scientific clusters. Go to the Kaggle CLI [GitHub](https://github.com/Kaggle/kaggle-cli) for detailed instructions in their [documentation](https://github.com/Kaggle/kaggle-cli/blob/main/docs/README.md).

### Kaggle API Installation

We will provide quick start instructions here to quickly share data on Kaggle. Pre-requisites: Python 3.11 or newer.

1. Install (or upgrade) the Kaggle CLI for python3 and check its version:
	```bash
	pip install --upgrade kaggle
	kaggle --version
	```
	API tokens require `kaggle` 1.8 or newer. **On Python 3.10 or older, pip installs `kaggle` 1.7.x without warning, and it only supports the [legacy credentials](#legacy-method-kagglejson).**
2. Create a Kaggle account [here](https://www.kaggle.com/) with a valid `<username>`.

### Kaggle Authentication

#### API Token (recommended)

1. Go to your API settings page [https://www.kaggle.com/settings/api](https://www.kaggle.com/settings/api) and click on 'Generate New Token' under the 'API' section. Copy the token.
2. Save the token to the default location and change the permissions:
	```bash
	mkdir -p ~/.kaggle
	vi ~/.kaggle/access_token  # paste token
	chmod 600 ~/.kaggle/access_token
	```
	Alternatively, set it as an environment variable (e.g. in `~/.bashrc` or a job script):
	```bash
	export KAGGLE_API_TOKEN=<your_token>
	```
3. Check that it works:
	```bash
	kaggle datasets list -s blastnet
	```
	Use this command rather than a download to test your credentials: recent versions of `kaggle` can download public datasets without logging in, so a successful download does not confirm that your token works.
4. Now you're ready to download and upload.

**Notes:**
* The token file is always read from `~/.kaggle/access_token`; `KAGGLE_CONFIG_DIR` does not change this. To keep the token elsewhere (e.g. `$HOME` is not mounted on compute nodes), set `KAGGLE_API_TOKEN` to the file path instead: `export KAGGLE_API_TOKEN=/path/to/access_token`. If that path does not exist, the CLI uses the path string itself as the token, which is then rejected as invalid (see below).
* `KAGGLE_API_TOKEN` takes precedence over `~/.kaggle/access_token`, and both take precedence over a legacy `kaggle.json`. If `KAGGLE_API_TOKEN` is set, `~/.kaggle/access_token` is not read at all, even when the variable's token is rejected, so a stale `export` in `~/.bashrc` hides a valid token file.
* An invalid or expired token is skipped without an error, so if a `kaggle.json` is also present, the CLI will silently fall back to it.
* With `kaggle` 2.1.1 or newer, you can instead log in through your browser with `kaggle auth login`. On a remote machine without a browser, run `kaggle auth login --no-launch-browser`, open the printed link on your local machine, and paste the verification code back into the terminal.

#### Legacy Method (kaggle.json)

Kaggle still accepts the older username/key credentials. Use this method if you are limited to `kaggle` 1.7.x or older.

1. Go to your API settings page [https://www.kaggle.com/settings/api](https://www.kaggle.com/settings/api) and, under 'Legacy API Credentials', click on 'Create Legacy API Key' to download a `kaggle.json` file.
2. Move the file to the default location and change the permissions:
	```bash
	mkdir -p ~/.kaggle
	mv kaggle.json ~/.kaggle/kaggle.json
	chmod 600 ~/.kaggle/kaggle.json
	```
	Alternatively, set the `KAGGLE_USERNAME` and `KAGGLE_KEY` environment variables to the `username` and `key` values in `kaggle.json`.
3. Now you're ready to download and upload.

### Kaggle Download

To download a single file from Kaggle:
```bash
kaggle datasets download <username>/<datasetname> -f <filename> 
```
To download all files from a dataset from Kaggle:
```bash
kaggle datasets download <username>/<datasetname> 
```
Here `<username>` is the username of the contributor.

### Kaggle Upload
To upload an entire dataset:

1. Initialize the uploading process by:
	```bash
	kaggle datasets init -p <path/to/dataset>
	```
2. This results in a [dataset-metadata.json](https://github.com/Kaggle/kaggle-api/wiki/Dataset-Metadata) file that you have to populate to fill in your dataset title in `"title"` and url in `"id"` via:
	```bash
	vi /path/to/dataset/dataset-metadata.json
	```
	**Note that only alphanumeric and hyphens - are allowed.**
3. Put your files into 3 folders (`<data>`, `grid`, and `<chem_thermo_tran>`), since Kaggle's API can only show 20 directories/files at most.
4. Upload your dataset (Kaggle automatically zips folders into .tar file) via:
	```bash
	kaggle datasets create -u -p <path/to/dataset> --dir-mode 'tar'
	```
	or update your previously created datasets with
	```bash
	kaggle datasets version  -h
	```
<!-- ___ -->


<!-- [Back to Top](#list-of-tutorials) -->

<!-- ___ -->


<!-- # SZ2 Lossy Compression

If a single snapshot of your data is more than 100 GB, consider lossy compresison via [SZ2](https://github.com/szcompressor/SZ). 

### SZ2 Installation

SZ2 is can be installed via command line:
```bash
git clone https://github.com/szcompressor/SZ.git
cd SZ
./configure --prefix=<install_dir>
make
make install
```

### SZ2 Compression

For 3D Files of a single flowfield, use the following command for point-wise compresseion with an error-bound `<bp>`:

```bash
cp <install_dir>/bin/sz .
./sz -z -f -i <scalar_filename.dat> -3 <Nx> <Ny> <Nz> -M PW_REL -P <bp>
```
 
where `<bp>` is typically expressed in decimal i.e. 0.01 for 1% error bound.

### SZ2 Decompression
For 3D SZ compressed files, decompress via:
```bash
cp <install_dir>/bin/sz .
./sz -x -f -s <scalar_filename.dat.sz> -3 <Nx> <Ny> <Nz>
```


___


[Back to Top](#list-of-tutorials)

___ -->


<!-- # BLASTNet Data Formats -->
