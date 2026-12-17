# Stable Diffusion 1.5 conditioned on image embeddings (study)

Study of replacing the text conditioning of Stable Diffusion 1.5 with frozen CLIP ViT-L/14 or DINOv2 image token embeddings, through a small trained MLP and trained cross-attention K,V.

Open `response.html` in a browser: it has one version per page section (V1 to V63) with a dropdown. The pictures it shows are in `results/` and `runs/`. Only the files the page uses are here; code and data are not.
