Harrison Pickett Sack Probability Model - Run Instructions

Author: Harrison Pickett
Project: NFL Sack Probability Model

Repository files included:
1. Harrison_Pickett_Sack_Probability_Model.ipynb
2. Harrison_Pickett_Sack_Probability_Model.html
3. Harrison_Pickett_Sack_Predictions_2023.csv
4. requirements.txt
5. README.md
6. README_Run_Instructions.txt

Raw data note:
The raw challenge data files are intentionally not included in the public GitHub repository. The completed HTML report and saved notebook outputs can be reviewed without the raw data.

Files needed only if rerunning the notebook locally:
1. drive-download-20260623T183713Z-3-001.zip
2. Dictonary.xlsx
3. Depth Chart Dictonary.xlsx
4. Snap Count Dictonary.xlsx
5. Dictonary Rosters.xlsx

The original challenge data zip should remain zipped. The notebook automatically extracts it into a local nfl_sack_challenge_data folder when it runs.

To run locally on Windows:
1. Install Python if it is not already installed. During installation, check the box for Add Python to PATH.
2. Put the notebook, requirements.txt, original data zip, and four dictionary Excel files into one folder.
3. Open that folder in File Explorer.
4. Click the address bar, type cmd, and press Enter. This opens Command Prompt in the project folder.
5. Install packages:
   py -m pip install -r requirements.txt
6. Open Jupyter Notebook:
   py -m notebook
7. In the browser window that opens, click Harrison_Pickett_Sack_Probability_Model.ipynb.
8. In Jupyter, select Kernel > Restart & Run All.

Expected outputs:
- The notebook should run end-to-end without errors when the raw data files are available.
- The final prediction file should be created as Harrison_Pickett_Sack_Predictions_2023.csv.
- The HTML file, Harrison_Pickett_Sack_Probability_Model.html, is included for easy review without running the notebook.
