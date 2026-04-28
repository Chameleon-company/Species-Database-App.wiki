
[compress_images.py](https://github.com/user-attachments/files/27151671/compress_images.py)

### Image Compression Script (Offline Optimization)

## Overview
This script compresses and optimises images for offline use in an application. It
processes images from an input folder (including subfolders), converts them to WebP
format, and saves them into a matching folder structure.
Features
• Supports .jpg, .jpeg, and .png
• Recursively processes subfolders
• Maintains folder structure in output
• Converts images to .webp for better compression
• Optional resizing for large images
• Displays compression results

## Installation
Make sure Python is installed, then install the required library:

pip install pillow

## Folder Structure
project_folder/
│
├── compress_images.py
├── input_images/
│ ├── acacia mangium/
│ │ ├── 1.png
│ │ └── 2.jpg
│ ├── albizia-lebbeck/
│ │ └── 1.png
│
└── optimized_images/

## How to Use
1. Place all images (including subfolders) inside input_images
2. Run the script: python compress_images.py
3. Compressed images will appear in optimized_images with the same folder structure

## Example Output
## Input:
input_images/
├── acacia mangium /
│ ├── 1.png
│ └── 2.jpg
├── albizia-lebbeck /
│ └── 1.png

## Output:
optimized_images/
├── acacia mangium /
│ ├── 1.webp
│ └── 2.webp
├── albizia-lebbeck /
│ └── 2.webp

## Configuration Options
Inside the script you can adjust:
MAX_SIZE = (1600, 1600) # resize limit (set to None to disable)
WEBP_QUALITY = 80 # compression quality (lower = smaller size)
• Lower quality = smaller file size but lower image quality
• Higher quality = better quality but larger file size

## Output Example
Done: input_images/ albizia-lebbeck /1.png
Original: 2.4 MB
Optimized: 320 KB
Saved: 86.7%

Created as part of SIT374 / Capstone project work to support offline media handling and
storage optimisation.