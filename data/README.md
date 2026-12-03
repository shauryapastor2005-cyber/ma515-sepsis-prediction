dataset access details
ma515 foundations of data science course project
body or doctor: what early sepsis models learn from icu data

dataset
early prediction of sepsis from clinical data, the physionet computing in cardiology challenge 2019, version 1.0.0
publisher: physionet
project page: https://physionet.org/content/challenge-2019/1.0.0/
training data folders: https://physionet.org/content/challenge-2019/1.0.0/training/
open access, no registration needed

files used
training_setA   20336 patients, hospital system A
training_setB   20000 patients, hospital system B
submitted here as training_setA.zip and training_setB.zip (about 41 mb in total)

ways to download
1. run cell 3 of MA515_Sepsis_Project.ipynb in google colab, it downloads both sets automatically
2. official mirror on aws, no account needed
   aws s3 sync --no-sign-request s3://physionet-open/challenge-2019/1.0.0/training/ ./training
3. official wget command from the physionet project page
   wget -r -N -c -np https://physionet.org/files/challenge-2019/1.0.0/training/

format
one pipe separated .psv file per patient, one row per hour of icu stay
40336 patients, 1552210 patient hours, 41 columns
8 vital signs, 26 laboratory values, 6 demographic and icu fields, SepsisLabel
missing measurements are stored as NaN

how the notebook uses it
cell 3 downloads and extracts both sets into /content/data
all later cells read from there and save results to google drive in MyDrive/ma515_sepsis

citation
Reyna MA et al. Early prediction of sepsis from clinical data: the PhysioNet/Computing in Cardiology Challenge 2019. Critical Care Medicine 48(2):210-217, 2020.
