## 🗃️ Download the Instruction-Tuning Datasets

Before fine-tuning the model, download our constructed instruction-tuning datasets from **[Hugging Face](https://huggingface.co/ziaxsys)** .

### 1: Material-Property Comparison Learning (our proposed learning)
Please download this dataset from the **[HuggingFace Material-Property Comparison Learning](https://huggingface.co/datasets/ziaxsys/material_comparative_learning_MCL)**
```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="ziaxsys/material_comparative_learning_MCL",
    repo_type="dataset",
    local_dir="./datasets/MCL",
    local_dir_use_symlinks=False,
)

print("Download completed!")
```
### 2: Direct Value (DV) Prediction (ablation study of training objective)
Please download this dataset from the **[HuggingFace Direct Value Prediction](https://huggingface.co/datasets/ziaxsys/direct_value_MCL)**
```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="ziaxsys/direct_value_MCL",
    repo_type="dataset",
    local_dir="./datasets/DV",
    local_dir_use_symlinks=False,
)

print("Download completed!")
```

## 📂  Download the Metallic material classification (MMC) dataset

Before performing the MMC downstream task, download our constructed the MMC dataset from **[Hugging Face](https://huggingface.co/datasets/ziaxsys/MMC_MCL)**. 
```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="ziaxsys/MMC_MCL",
    repo_type="dataset",
    local_dir="./datasets/MMC",
    local_dir_use_symlinks=False,
)

print("Download completed!")
```
