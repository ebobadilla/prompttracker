# PromptTracker

PromptTracker is a symbolic music system.

It generates tracker patterns as data, not final audio.
Sound rendering is deterministic; musical meaning remains human-driven.

Quick start:
1. Put your `.pt` pattern files in `patterns/`
2. (Optional) Put your `.map` instrument kits in `kits/`
3. Put your WAV samples (PCM 16-bit) in `samples/`
4. Run:
   python compiler.py

The generated `.xm` files will appear in `output/`.
