# Technical correction package — review before use
Contains source notebooks with cleared outputs; original completed evidence remains in PUSL3123_Review.zip.
Changes: synchronized CUDA epoch training timers, numeric width/depth plot axes, hardware logging,
split-size/coverage checks, clean queue log and explicit order. No changes to architecture, seed,
optimizer, data preprocessing, or checkpoint selection. Observations refer to the previous run
and must be checked and updated against new outputs. No GPU retraining or runtime testing performed here.
Review and understand each change; verify your assessment's permitted AI use before submitting any AI-assisted changes.

## Run
Use a new extracted folder. Install a compatible CUDA-enabled PyTorch and torchvision build
for your GPU and Python environment (original environment: Python 3.12.10, torch 2.11.0+cu128,
torchvision 0.26.0+cu128). Install the remaining dependencies with pip install -r requirements.txt.
Ensure the python3 Jupyter kernel uses that environment. Run python run_gpu_queue.py from this folder.
The runner requires CUDA; notebooks use GPU if available. CIFAR-10 downloads automatically.
Keep all four notebooks together. Exercise 2 depends on Exercise 1's saved checkpoint and JSON.
Results, figures, checkpoints and executed notebook copies are generated locally.
Do not submit old outputs alongside revised source as if they were newly generated.
Check QUEUE COMPLETE, all result tables and updated figure, then reconcile report and observations.
