# Setup Instructions

## Directory Structure

This project expects the following directory structure:

```
US-Baby_Names-Exploration/
├── US Baby Names Exploration.ipynb    # Main analysis notebook
├── names/                              # Raw SSA data files (required)
│   ├── yob1880.txt
│   ├── yob1881.txt
│   └── ...                             # (through yob2019.txt)
├── data/                               # Generated output (auto-created)
│   ├── all_names.csv                   # Consolidated data (git-ignored)
│   └── all_names.parquet               # Parquet format (git-ignored)
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Git ignore rules
├── README.md                           # Project documentation
└── SETUP.md                            # This file
```

## Getting the Data

### Option 1: Download from Data.gov

1. Visit the [SSA Baby Names dataset](https://catalog.data.gov/dataset/baby-names-from-social-security-card-applications-national-data)
2. Download the national data ZIP file
3. Extract all `.txt` files to the `names/` directory in your project root

### Option 2: Environment Variable (Optional)

If you prefer to store the data elsewhere, you can use an environment variable:

1. Create a file named `.env` in the project root:
```bash
names_dir=/path/to/your/names/directory
```

2. The notebook will automatically use this path if available

## Running the Analysis

1. **Install dependencies**:
```bash
pip install -r requirements.txt
```

2. **Verify data location**:
   - Ensure the `names/` directory contains `.txt` files named `yob####.txt`
   - Each file should contain three columns: name, sex, count

3. **Launch Jupyter**:
```bash
jupyter notebook "US Baby Names Exploration.ipynb"
```

4. **Run the notebook**:
   - Click "Cell" → "Run All" or run cells individually
   - The first run will create the `data/` directory and generate output files

## Outputs

The notebook generates two files (both are git-ignored):

- `data/all_names.csv` - Consolidated dataset in CSV format
- `data/all_names.parquet` - Compressed Parquet format (faster loading)

## Troubleshooting

### "Input directory not found"

**Solution**: Ensure the `names/` directory exists and contains the SSA data files.

### "No files were loaded"

**Solution**: Check that files are named `yob####.txt` where `####` is a 4-digit year (1880-2019).

### Module not found errors

**Solution**: Install requirements:
```bash
pip install -r requirements.txt
```

### Path issues on Windows

The notebook handles both Windows and Unix-style paths. If you encounter path errors, check that:
- There are no spaces in your directory names
- You're using forward slashes (/) in the `.env` file

## Data Format

Each yearly file (e.g., `yob1880.txt`) should contain:
```
Mary,F,7065
Anna,F,2604
Emma,F,2003
...
```

Format: `name,sex,count` (no header row)

## License Note

Remember to review the SSA data usage terms and cite the dataset appropriately in any publications or presentations.
