## Instructions to Run the Notebooks in Azure ML Studio
The steps below assume that you have an Azure account and access to the [Azure ML Studio](https://ml.azure.com/). The entire one-time setup process may take up to 20 minutes.

### Step 0: Add a Compute Instance
In Azure ML Studio, [add a compute instance](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-create-manage-compute-instance?tabs=python) and pick any CPU-based instance (No GPU required, but we recommend at least 4 CPU cores and 8GB of RAM). <br>
<img width="657" alt="azure1" src="https://user-images.githubusercontent.com/15709723/117559437-17463180-b03a-11eb-9e8d-d4539d1502f2.png">

Once the compute instance is running, open the terminal and then run Steps 1-8 below.
<img width="900" alt="azure2a" src="https://user-images.githubusercontent.com/15709723/117582205-b6f4d580-b0b5-11eb-9b83-eb2004ad9b19.png">


### Step 1: Create a Conda Environment
```bash
conda create --name anomalib_env python=3.8 -y
```

### Step 2: Activate the Environment
```bash
conda activate anomalib_env
```

### Step 3: Clone Anomalib
```bash
git clone https://github.com/openvinotoolkit/anomalib.git
```

### Step 4: Change Directory to anomalib
```bash
cd anomalib
```

### Step 5: Upgrade pip and Install Requirements
```bash
python -m pip install --upgrade pip
pip install .[full]
```

### Step 6: Add anomalib_env to PATH
```bash
set PATH="/anaconda/envs/anomalib_env/bin;%PATH%"
```

### Step 7: Run the Notebooks!
To run the notebooks, click on Notebooks and refresh your Files: <br>
<img width="546" alt="azure3a" src="https://user-images.githubusercontent.com/15709723/117580814-a725c300-b0ae-11eb-93bf-007779c26075.png">

Note: Please also make sure you are using the 'anomalib_env' environment (not Python 3). That's all :) Happy coding. 
![image](https://user-images.githubusercontent.com/1720147/162269003-7937b47c-484f-416c-97c7-bb869376ff68.png)
