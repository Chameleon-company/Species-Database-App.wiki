[upload_media.py](https://github.com/user-attachments/files/27621011/upload_media.py)

# Overview

This script was created to automate the uploading of project media files to Supabase Storage for the Species Database App. The uploader supports both image and video uploads while preserving folder structures and automatically generating public URLs.

The system was designed to simplify large media uploads and reduce manual work when managing species images and videos.

# Features

* Uploads `.webp`, `.jpg`, `.png`, `.gif` images
* Uploads `.mp4`, `.mov`, `.avi`, `.mkv`, `.webm` videos
* Automatically creates missing Supabase buckets
* Deletes old bucket contents before reuploading
* Preserves local folder structure
* Cleans file paths for web-safe URLs
* Generates public URLs automatically
* Exports all uploaded URLs into a text file
* Supports nested species folders
* Works with large batches of media

# Folder Structure

Example folder structure:

superbase uploader/

├── upload_media.py
├── .env
├── uploaded_links.txt

├── species_images/
│   └── Photos/
│       └── Acacia mangium/
│           ├── image1.webp
│           └── image2.webp

└── species_videos/
├── Albizia lebbeck.mp4
├── Delonix regia.mp4
└── Eucalyptus alba.mp4

# Required Python Packages

Install required packages using:

pip install supabase python-dotenv

Environment Variables

Create a `.env` file in the same folder as the script.

Example:

SUPABASE_URL=[https://your-project.supabase.co/](https://your-project.supabase.co)
SUPABASE_KEY=YOUR_SERVICE_ROLE_KEY

# Important:

* The script requires the `service_role` key
* The public anon key will not work for bucket creation/deletion

# Buckets Used

The script uploads media into two Supabase Storage buckets:

* `species_images` → stores uploaded images
* `species_videos` → stores uploaded videos

Both buckets are created automatically if they do not already exist.

