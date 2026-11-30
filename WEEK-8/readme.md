# WEEK-8 — Attention in PyTorch

Implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. 

Files
   
     main.py 
   
     requirements.txt — torch

Run
 
     pip install -r requirements.txt
then
     py main.py

Expected output (shapes only — numbers are random every run)

Scaled Dot-Product Attention: Output Shape torch.Size([1, 3, 4])

Multi-Head Attention (embed_dim=8, num_heads=2): Attention Weights Shape torch.Size([1, 2, 3, 3]), Output Shape torch.Size([1, 3, 8])
