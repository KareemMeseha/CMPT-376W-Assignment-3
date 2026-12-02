# LogLens Setup and Usage

These instructions explain how to obtain LogLens, run it on the sample CSV, and troubleshoot common problems. They assume some previous experience with CSV files and a terminal, but no familiarity with LogLens is needed.

For an overview of the tool, see the [LogLens README](../README.md).

## Requirements

- Python 3.10 or newer.
- The LogLens project files, including the sample file, `data/sample_logs.csv`, to follow the sample run.

LogLens uses only the Python standard library. No third-party packages or pip installations are required. 

## Obtaining the Project Files

1. Open the [LogLens repository](https://github.com/KareemMeseha/CMPT-376W-Assignment-3) and select **Code -> Download ZIP**.
2. Extract the downloaded ZIP file.
3. Open a terminal and use `cd` to navigate to the extracted folder containing `loglens.py`. This folder is the repository root.
4. Check that the sample file is available at `data/sample_logs.csv` inside that folder.

Run all commands in this guide from the repository root. 

## Verify the Setup

From the repository root, run:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

If your computer uses `python3` or `py`, replace `python` with that launcher.

For filtering examples and instructions for your own CSV files, see [Use Your Own File in the README](../README.md#use-your-own-file).

## Troubleshooting

- **Python command not found:** Try `python3` or `py` instead of `python`. Ensure Python 3.10 or newer is installed.
- **Script or CSV file not found:** Check that your terminal is in the repository root, where `loglens.py` is located. Check that the CSV path matches the file's location.
- **CSV column error:** Check that the file contains the exact headers `timestamp`, `level`, and `message`. See the [input format requirements](../README.md#input-format).
- **Command-line argument error:** Include the required `--file` argument. If you use `--level`, choose `INFO`, `WARN`, or `ERROR` in uppercase.

## Report a Problem

If the troubleshooting steps do not resolve your problem, see [Get Help in the README](../README.md#get-help) for reporting instructions.
