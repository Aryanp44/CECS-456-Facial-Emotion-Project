- Install Python 3.12 and VS Code with the Python and Jupyter extensions.

- Clone this repository and open the project folder in VS Code.

- Open a terminal in the project folder, create a virtual environment, and install the dependencies.

  **macOS or Linux**

  ```bash
  python3.12 -m venv .venv
  source .venv/bin/activate
  python -m pip install -r requirements.txt
  ```

  **Windows (PowerShell)**

  ```powershell
  py -3.12 -m venv .venv
  .\.venv\Scripts\python.exe -m pip install -r requirements.txt
  ```

- Download [FER-2013](https://www.kaggle.com/datasets/msambare/fer2013) from Kaggle.

- Create a folder named `data` next to the notebook. Extract `train` and `test` directly into it, keeping the emotion folders inside each one.

  ```text
  facial_emotion_recognition.ipynb
  data/
      train/
      test/
  ```

- Open [facial_emotion_recognition.ipynb](facial_emotion_recognition.ipynb) in VS Code. Click **Select Kernel** and choose `.venv`.

- Click **Run All** to train the CNN for 30 epochs. The notebook uses CUDA or Apple MPS when available. Otherwise, it runs on the CPU.
