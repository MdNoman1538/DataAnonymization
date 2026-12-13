## Supported file types
 
**Data files** (the format is checked when a file is chosen):
`.csv`, `.tsv`, `.txt`, `.json`, `.xml`, `.yaml`, `.xlsx`, `.xls`, `.xlsm`, `.sql`, `.sqlite`, `.db`, `.accdb`, `.mdb`, `.parquet`, `.avro`, `.orc`, `.h5`, `.hdf5`, `.mat`, `.nc`
 
**Config files:**
`.ini`, `.json`, `.yaml`, `.yml`, `.xml`, `.toml`, `.properties`
 
Some formats pass the check but cannot be loaded yet. The reader currently handles `.csv`, `.xlsx`, `.xls`, `.json`, `.yaml`, `.yml`, `.xml`, `.mat`, `.parquet`, `.h5`, `.db` and `.txt`. Any other extension raises an "Unsupported file type" error.
 
## Project layout
 
| File | Purpose |
|---|---|
| `DAhomepage.py` | Main window and entry point |
| `ReadData.py` | Reads data files by extension |
| `ReadConfig.py` | Config reader (empty, to be written) |
| `validation.py` | Lists of accepted file types and the checks that use them |
| `DA_logo.png` | Logo shown in the window |
 
## Requirements
 
- Python 3.9 or newer, with Tkinter (included in most Python installs)
- `pandas`, `Pillow`, `PyYAML`, `h5py`, `scipy`
- `openpyxl` for Excel files and `pyarrow` for Parquet files (used by pandas)
 
```bash
pip install pandas pillow pyyaml h5py scipy openpyxl pyarrow
```
 
## Running the tool
 
```bash
python DAhomepage.py
```
 
Before the first run, open `DAhomepage.py` and change `logo_path` to the location of `DA_logo.png` on your computer. It is currently set to an absolute path on the author's machine, so the window will not start without this change.
 
## Using the window
 
1. Click **Upload Data File!** and choose the file to anonymize.
2. Click **Upload Config File!** and choose the configuration file.
3. Click **Select Output Directory** and choose where results should go.
 
A file with an unaccepted extension shows "File Type is Invalid" in the window.
 
## Planned work
 
- Read the config file and turn it into anonymization rules.
- Apply the rules (for example removing, masking or generalizing fields) and save the result to the output folder.
- Load the remaining accepted formats.
- Replace the absolute logo path with a path relative to the project.
 
## Author
 
Md Abdullah Al Noman, University of Oulu.
 
