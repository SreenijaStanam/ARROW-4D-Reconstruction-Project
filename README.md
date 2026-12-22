## Contributions of Each Member

### Sreenija Stanam — Query Decoder, Losses, and Training

I designed and implemented the query encoder with Fourier pixel features, RGB patches, and observation identity tokens. I also worked on the cross-attention decoder, which had prediction heads for 3D coordinates, visibility, confidence, and displacement.

Additionally, I worked on the scale-normalized coordinate loss and the auxiliary confidence and displacement losses. I helped with the training pipeline, including experimenting with the learning rate, logging, and checkpoints.

I conducted smoke tests, overfitting experiments, hyperparameter experiments, and testing of pretrained backbones.

Contributed to Sections 2 and 3 of the report.

### Elsa Gui — Data, Evaluation, and Pretrained Model

I selected and set up the PointOdyssey dataset, which included streaming a larger portion of the training split and verifying its camera pose convention. I built the dummy and real data loaders for training models, including cropping, intrinsics adjustment, query sampling with occluded targets, and time-based training, validation, and test splits.

I also implemented the evaluation metrics and evaluation script and obtained the static-baseline results. Additionally, I built and trained a version of the model with a DINOv2 backbone, ran tests, overfitting checks, and full training runs on Google Colab, and evaluated the final checkpoints.

Contributed to Sections 3, 4, 5, 6, and 7 of the report.

### Swara Ramesh — Encoder and Multi-View Transformer

I implemented the from-scratch image encoder with 16 × 16 patches, learned position embeddings, and frame identity tokens. I added camera and time conditioning through Plücker ray embeddings from the camera poses and Fourier time embeddings.

I also built the multi-view transformer with alternating per-frame and global attention. I integrated the encoder with the query decoder into our first model, the from-scratch baseline in Table 1, wrote and ran smoke tests, and debugged the end-to-end model.

I also ran multiple model training experiments on Google Colab and on my laptop's GPU.

Contributed to Sections 3 and 5 of the report.

### Noah Tsai — Final Model Training, Baselines, Visualization, and Experiments

I set up the shared repository and environment and wrote the interface specification for the data and model inputs and outputs.

I trained our final model on Modal cloud GPUs and scaled our training set from 22 to 97 PointOdyssey scenes. I implemented the triangulation (Lucas–Kanade tracking with DLT) and constant-depth baselines and evaluated them on the same test queries as our model.

I also built an interactive 3D viewer comparing ground truth, triangulation, and our predictions as point clouds, per-pixel reconstructions, and 3D tracks.


