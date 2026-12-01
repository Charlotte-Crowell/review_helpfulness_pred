# Predicting Product Review Helpfulness using LLMs
CS523 final project. Contains the code needed to reproduce the experiments performed in the project, as well as links to the models and datasets used in the project.

## Dataset
For access to the **feature-enginereed dataset**, click [here](https://huggingface.co/datasets/Charlotte-Crowell/cs523projectdata) to download it from Hugging Face.

## Models
For access to the **trained Qwen3 models** from this experiment, click [here](https://huggingface.co/Charlotte-Crowell/cs523projectmodels) to download them from Hugging Face.

## Notebook Usage
Use the included _requirements.txt_ to `pip install` the libraries needed to run the project. Note: if the torch dependency will not install, remove torch and torchvision from the file and install them directly from the [PyTorch website](https://pytorch.org/get-started/locally/). 

 To download the book and video game review data and metadata used in this project, visit the Amazon Reviews '23 dataset page [here](https://amazon-reviews-2023.github.io/). Once you have installed those, you can run the notebooks in the following order:
- partition_data.ipynb
- clean_data.ipynb
- visualized_data.ipynb
- train_model.ipynb
- test_model.ipynb

More instructions on how to use each of these notebooks can be found in the markdown inside each of them.
