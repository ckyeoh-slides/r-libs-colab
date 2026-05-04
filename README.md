# 📦 R Library for Colab (Classroom Use)

This repository hosts a **pre‑built R library** used in our course’s Colab notebooks.  
Instead of installing packages every session, the notebook downloads a single ZIP file from the **Latest Release** and loads it into Colab’s RAM.

## Why this exists
Colab resets its environment frequently, and installing R packages each time is slow and inconsistent.  
By providing a pre‑built library:

- everyone uses the **same package versions**
- notebooks start **faster**
- the workflow is **more stable**
- no Google Drive is required

## What’s inside
The ZIP file contains a small set of R packages commonly used in class, such as:

- tidyverse  
- plotly  
- qcc  
- htmlwidgets  

(Exact contents may change over time.)

## How students use it
You don’t need to download anything manually.  
Your Colab notebook automatically:

1. downloads the ZIP from the **Latest Release**
2. extracts it into RAM
3. sets `.libPaths()` to use it

Everything happens behind the scenes.

## How it’s maintained
The instructor updates the library occasionally (usually once per semester).  
The filename and release tag stay the same, so student notebooks never need to change.

## If you’re curious
You can explore the Releases tab to see the current library file.  
But for normal coursework, you don’t need to interact with this repo directly.
