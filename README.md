Yes! Here it is in proper .md format (you can copy/paste directly into a file named README.md):

# overhead-sigmark-study

This project contains an experimental setup and analysis pipeline for measuring **overhead/energy consumption** during **Sigmark message sequences**, using **Siglent power measurements** as the data source.

It includes:
- raw measurement data (Siglent exports)
- chunked/processed datasets
- Jupyter notebooks for chunking + analysis
- scripts used during experiments
- generated result figures

---

## Project Structure

```bash
overhead-sigmark-study/
├── Analysis/
│   ├── DataChunking_sigmark_overheadtest.ipynb
│   └── DataProcessing sigmark overhead test.ipynb
│
├── ChunkedData/
│   ├── sigmark_2_siglent.<timestamp>.CH1.csv
│   ├── sigmark_5_siglent.<timestamp>.CH1.csv
│   └── ...
│
├── RawData/
│   ├── 2-dec-2025/
│   │   └── siglent.<timestamp>.CH1_homemade_script.csv.zip
│   └── OLD/
│       └── 24-oct-2025 Nilma Jesper/
│           ├── siglent.<timestamp>.CH1.csv
│           └── ...
│
├── Results/
│   └── energy_pr_no_of_message.png
│
└── Scripts/
    └── homemade_script.sh


⸻

Data Overview

RawData

Contains original Siglent exports collected during experiments.
	•	RawData/2-dec-2025/ contains zipped Siglent output from the measurement run.
	•	RawData/OLD/ contains earlier experimental runs.

ChunkedData

Contains processed CSV files produced from the raw data. Files are named like:

sigmark_<message_count>_siglent.<timestamp>.CH1.csv

Each chunked CSV contains experiment metadata + power samples.

Example columns:
	•	id1, id2 (experiment identifiers)
	•	start_time (start timestamp for the experiment window)
	•	channelId (Siglent channel, e.g., CH1)
	•	exp_duration (expected duration in ms)
	•	count (number of messages in the sequence)

⸻

Analysis Notebooks

1) DataChunking_sigmark_overheadtest.ipynb

Used to:
	•	load raw Siglent files
	•	clean/normalize
	•	split into experiment windows/chunks
	•	export into ChunkedData/

2) DataProcessing sigmark overhead test.ipynb

Used to:
	•	load the chunked CSV datasets
	•	compute energy/power metrics
	•	visualize trends
	•	compare overhead relative to number of messages

⸻

Scripts

homemade_script.sh

Shell script used to run the Sigmark sequences and trigger stop/start sequences.

This script is part of the experimental procedure and should be executed on the machine connected to the Sigmark system and measurement setup.

⸻

Requirements

This project is notebook-based and uses standard Python scientific tooling.

Suggested environment:
	•	Python 3.10+
	•	Jupyter Notebook / JupyterLab
	•	pandas
	•	matplotlib
	•	seaborn
	•	scikit-learn
	•	statsmodels

Install dependencies:

pip install pandas matplotlib seaborn scikit-learn statsmodels jupyter


⸻

How to Run

Step 1 — Chunk raw data

Open:

Analysis/DataChunking_sigmark_overheadtest.ipynb

Run all cells to generate chunked experiment files into:

ChunkedData/

Step 2 — Process + visualize

Open:

Analysis/DataProcessing sigmark overhead test.ipynb

Run all cells to generate analysis plots and statistics.

⸻

Output

Results/plots are stored in:

Results/

Example output:
	•	energy_pr_no_of_message.png (energy per number of messages)

⸻

Notes / TODO
	•	Validate that chunking logic matches the experiment timestamps correctly.
	•	Verify whether energy computation assumptions are consistent across all runs.
	•	Confirm measurement trustworthiness (noise, sampling rate, etc.)

⸻

Authors / Contributors
	•	Nilma Abbas
    •	Maja Kirkeby
	•	Jesper Nordentoft