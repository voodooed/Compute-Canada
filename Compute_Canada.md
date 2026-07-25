# Steps:

1. **Make SSH key.**
2. **Go to Compute Canada Account – Add SSH key**
3. **Open VS code:**
   - Install Remote - SSH
   - Enter ssh connection command: `ssh viveka21@nibi.alliancecan.ca`
4. **Hit Refresh**
5. **Change Directory -** `cd projects/def-rkmishra-ab/viveka21/`
6. **To kill the VSCode server from cmd in case SSH VSCode is not connecting:** 
   - `pkill -u viveka21 -f vscode-server`
7. **To kill a job** 
   - `scancel JOBID`
8. **information about available nodes** 
   - `sinfo`

9. **For uploading files from local to remote** 
   - scp "/DATA2/Vivek/0.Sim2Real_RGB/0.Diffusion/Data/EPE_Carla2Real.zip" viveka21@nibi.alliancecan.ca:/home/viveka21/scratch/Sim2Real_RGB_Diffusion/data/Carla

   - scp "/DATA2/Vivek/Vivekk/Data/CADC/Data_Objective_4/Same_Domain_Clear.zip" viveka21@graham.computecanada.ca:/home/viveka21/projects/def-rkmishra-ab/viveka21/Data_Objective_4/CADC

10. **For downloading files from remote to local** 

   - scp viveka21@nibi.alliancecan.ca:/home/viveka21/scratch/Apratim/aacb/log.zip /DATA2/Vivek/00.SF-R2D2 - **Ensure there is no space between anywhere e.g. make Objective_4 instead of Objective 4**

   - scp viveka21@nibi.alliancecan.ca:/home/viveka21/scratch/SF_R2D2/3DGS/3dgs_output/extracted/colored_pointcloud.ply /DATA2/Vivek/00.SF-R2D2/Code/Objective_2/output - **Ensure there is no space between anywhere e.g. make Objective_4 instead of Objective 4**

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

- **SSH Key Linux (blohani) -** `/home/vivek/.ssh`
- **SSH Key Windows (IITK) -** `C:\Users\admin\.ssh`
- **Remote server password:** `voodooed`
- **Passphrase:** `voodooed`

- **VSCode:**
  - Enter the SSH connection command: `ssh viveka21@graham.computecanada.ca`
  - For changing directory and going to my server: `cd projects/def-rkmishra-ab/viveka21/`

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# Resource Allocation Command

Use OnDemand
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# Source Virtual Environment and Module:

# Use this - Karen 
module load StdEnv/2023 python/3.11.5
# or module load StdEnv/2023 python/3.11.5 gcc opencv
source /home/viveka21/projects/def-rkmishra-ab/viveka21/venv/bin/activate

# Creating new Virtual Environment:
module load StdEnv/2023 python/3.11.5
virtualenv --no-download ENV
source ENV/bin/activate
pip install --no-index --upgrade pip
pip install -r venv_requirements.txt

#Check
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))" #Check
python -m pip install torch==2.6.0 torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu122


# Saving Module
module save my_modules


module load ipython-kernel/3.8 – If not saved in my_modules

sbatch job1.sh

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# Scripts

#To run a file
python /home/viveka21/projects/def-rkmishra-ab/viveka21/ReaLiTy/Trial/PICGAN_1.0/main.py

•	To install any package add --no-index in front e.g. pip install pandas --no-index
# #################################################################################################
# NIBI Existing Installation just run and go
# 1️⃣ Restore your saved modules
module restore my_modules

# 2️⃣ Activate your virtual environment
source ~/VENVP_NIBI/bin/activate

# 3️⃣ (Optional) confirm PyTorch is installed and correct version
python -c "import torch; print('PyTorch:', torch.__version__)"

# 4️⃣ Verify GPU availability
python -c "import torch; print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None')"

# 5️⃣ Navigate to your project and run your code
cd /home/viveka21/projects/def-rkmishra-ab/viveka21/ReaLiTy/Trial/PICGAN_1.0
python main.py



XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
# NIBI New Installation
# 1️⃣ Purge any old modules
module purge

# 2️⃣ Load the standard environment, Python, and CUDA
module load StdEnv/2023 python/3.11 cuda/12.2

# 3️⃣ (Optional) check which modules are loaded
module list

# 4️⃣ Activate your virtual environment
source ~/VENVP_NIBI/bin/activate

# 5️⃣ Install / confirm correct PyTorch version for H100 GPUs
# Only needed once if already installed
python -m pip install torch==2.6.0 torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu122

# 6️⃣ Verify GPU availability
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None')"

# ✅ Output should be:
# PyTorch: 2.6.0
# CUDA available: True
# GPU: NVIDIA H100 80GB HBM3

# 7️⃣ Navigate to your project and run your code
cd /home/viveka21/projects/def-rkmishra-ab/viveka21/ReaLiTy/Trial/PICGAN_1.0
python main.py

# ########################################################################
# Venv using ssh
module purge
module load StdEnv/2023 python/3.11
# optional: module load scipy-stack/2023a if needed

python -m venv --system-site-packages ~/VENVP_NIBI_CC
source ~/VENVP_NIBI_CC/bin/activate
python -m pip install --upgrade pip setuptools wheel
pip install --no-index torch torchvision torchaudio Pillow


# Salloc

salloc --account=def-rkmishra-ab_gpu \
       --time=06:00:00 \
       --mem=64G \
       --cpus-per-task=4 \
       --gpus-per-node=h100:1 \

salloc --account=def-rkmishra-ab_gpu \
       --time=02:00:00 \
       --mem=32G \
       --cpus-per-task=4 \
       --gpus-per-node=h100_1.10:_1

salloc --account=def-rkmishra-ab_gpu \
       --time=02:00:00 \
       --mem=32G \
       --cpus-per-task=4 \
       --gpus-per-node=h100_2.20:_1

# Running a frozen terminal in a new one

srun --jobid=12151309 --pty bash
