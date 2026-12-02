# LogLens

LogLens is a local command-line Python script that counts records in CSV log files. This guide is for undergraduate computing students and new technical interns who understand basic CSV files and have some experience using a terminal. No previous experience with LogLens is required. LogLens reads your CSV without modifying it and processes the data locally without uploading it. It does not repair logs or diagnose system failures.

## Requirements

- Python 3.10 or newer.
- No third-party packages or pip installation are required (LogLens uses only the Python standard library).

## Get Started

Follow the [Setup instructions](docs/INSTALL.md) to download the project files and verify your setup.

## Sample Run

Run these commands from the repository root, where `loglens.py` is located. The examples use `python`. If your computer uses `python3` or `py` instead, replace `python` with that.

To count records with the `ERROR` log level in the included sample file:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

The `--level` argument is optional. To count all records, remove it:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

## Input Format

Your CSV file must contain these exact column headers:

- `timestamp`
- `level`
- `message`

Accepted log levels are `INFO`, `WARN`, and `ERROR` (uppercase).

See the included [sample CSV file](data/sample_logs.csv) for an example.

## Use Your Own File

From the repository root, run the following command, replacing `mylog.csv` with the path to your CSV file:

```bash
python loglens.py --file mylog.csv
```

The `--file` argument is required. To count only records at a particular log level, add `--level` followed by `INFO`, `WARN`, or `ERROR`:

```bash
python loglens.py --file mylog.csv --level ERROR
```

To view the available command line options:

```bash
python loglens.py --help
```

## Get Help

For setup guidance, see the [Setup and usage instructions](docs/INSTALL.md).

If you need to open a GitHub issue, describe the problem, the steps you followed, and any error messages you received. Review these details for any sensitive information before posting. Do not post any private log data publicly. If an example is needed, provide a sanitized, minimal example instead of your entire original CSV.