## 🗃️ Download the Instruction-Tuning Datasets

Before fine-tuning the model, download the instruction-tuning datasets from **[Hugging Face](https://huggingface.co/datasets/ulinnuha/material_comparison)**  and save them to the `./dataset/paired_datasets` directory.

### Step 1: Download the datasets

```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="ulinnuha/material_comparison",
    repo_type="dataset",
    local_dir="./dataset/paired_datasets",
    local_dir_use_symlinks=False,
)

print("Download completed!")
```
