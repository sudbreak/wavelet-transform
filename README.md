📌 Overview



This project focuses on wavelet transform–based signal analysis, primarily applied to biomedical data. It includes:



Continuous Wavelet Transform (CWT) analysis

Signal preprocessing and normalization

Visualization of time-frequency representations

Auxiliary scripts for working with patient datasets



This project focuses on wavelet transform–based signal analysis applied to biomedical data. It integrates:



MATLAB — signal processing and wavelet analysis

SQL (PostgreSQL) — database schema and queries

Python — data ingestion and database interaction



The repository combines MATLAB scripts for signal analysis and Python tools for database interaction.



📂 Project Structure

Wavelet-Transform-main/

│

├── Scripts for database/

│   ├── main.py              # Python scripts for working with database

│   ├── lungs.sql           # SQL schema / queries

│   ├── Patients.xlsx       # Input dataset

│   └── READ.me

│

├── wavelet analysis/

│   ├── \*.m                 # MATLAB scripts for wavelet analysis

│   ├── \*.mat               # Example signal data

│   ├── \*.png               # Visualization results

│   └── READ.me



⚙️ Functionality

1\. Wavelet Analysis (MATLAB)



The wavelet analysis folder contains scripts for:



Continuous Wavelet Transform (CWT)

Signal modeling and transformation

Noise analysis (SNR)

Correlation analysis

Visualization of time-frequency representations



Key files:



wavelet\_transform.m

wavelet\_transform\_withnorm.m

CWTTimeFrequencyExample.m

helperCWTTimeFreqPlot.m





2\. Database Layer (SQL + Python)



The project includes a database component for storing patient data.



SQL (PostgreSQL)

Database schema definition (lungs.sql)

Tables for storing patient and disease data

Structured queries for data insertion and management

Python Integration

Reads patient data from Excel (Patients.xlsx)

Inserts records into PostgreSQL database

Connects to database using psycopg2





🗄 Database Schema



The database includes tables such as:



patients

disease\_covid19



Defined in:



Scripts for database/lungs.sql



🛠 Requirements

MATLAB

MATLAB with Signal Processing / Wavelet Toolbox

Python

Python 3.x

Required libraries:

pip install psycopg2 openpyxl numpy

Database

PostgreSQL



🚀 How to Run

MATLAB Part

Open MATLAB

Navigate to:

wavelet analysis/

Run scripts such as:

CWTTimeFrequencyExample



Python Part

Configure database connection in main.py:

lib.connect(

&#x20;   dbname="lungs",

&#x20;   user="postgres",

&#x20;   password="your\_password",

&#x20;   host="127.0.0.1",

&#x20;   port="5432"

)

Run:

python main.py



Setup Database

Create a PostgreSQL database:

CREATE DATABASE lungs;

Execute SQL script:

psql -U postgres -d lungs -f lungs.sql





📊 Data

.mat files — signal data

.xlsx — patient records

.png — visualization examples



⚠️ Notes

Database credentials are hardcoded and should be changed before use.

The project structure contains nested folders; consider simplifying for production use.

Some scripts may require manual adjustment depending on MATLAB version.



