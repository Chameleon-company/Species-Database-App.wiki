[upload_media.py](https://github.com/user-attachments/files/27621011/upload_media.py)

# Overview

This script was created to automate the uploading of project media files to Supabase Storage for the Species Database App. The uploader supports both image and video uploads while preserving folder structures and automatically generating public URLs.

The system was designed to simplify large media uploads and reduce manual work when managing species images and videos.

Features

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

Folder Structure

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

Required Python Packages

Install required packages using:

pip install supabase python-dotenv

Environment Variables

Create a `.env` file in the same folder as the script.

Example:

SUPABASE_URL=[https://your-project.supabase.co/](https://your-project.supabase.co)
SUPABASE_KEY=YOUR_SERVICE_ROLE_KEY

Important:

* The script requires the `service_role` key
* The public anon key will not work for bucket creation/deletion

Buckets Used

The script uploads media into two Supabase Storage buckets:

* `species_images` → stores uploaded images
* `species_videos` → stores uploaded videos

Both buckets are created automatically if they do not already exist.

How the Script Works

1. Loads Environment Variables

The script loads Supabase credentials from the `.env` file using `python-dotenv`.

2. Connects to Supabase

The script creates a Supabase client using:

create_client(SUPABASE_URL, SUPABASE_KEY)

3. Checks / Creates Buckets

The script:

* checks whether `species_images` exists
* checks whether `species_videos` exists
* creates missing buckets automatically

4. Deletes Existing Media

Before uploading new files, the script removes all existing files inside both buckets.

This ensures:

* outdated media is removed
* duplicate uploads are avoided
* the storage remains clean

5. Scans Local Media Folders

The script recursively scans:

species_images/
species_videos/

including all subfolders.

6. Cleans File Paths

The uploader automatically:

* replaces spaces with underscores
* removes brackets
* converts paths into web-safe URLs

Example:

Original:
Photos/Acacia mangium/Copy of IMG (1).webp

Uploaded:
Photos/Acacia_mangium/Copy_of_IMG_1.webp

7. Uploads Media Files

Supported image formats:

* `.webp`
* `.jpg`
* `.jpeg`
* `.png`
* `.gif`

Supported video formats:

* `.mp4`
* `.mov`
* `.avi`
* `.mkv`
* `.webm`

8. Generates Public URLs

After upload, the script automatically generates public Supabase URLs.

Example:

[https://project.supabase.co/storage/v1/object/public/species_images/Photos/Acacia_mangium/image1.webp](https://project.supabase.co/storage/v1/object/public/species_images/Photos/Acacia_mangium/image1.webp)

9. Exports Uploaded Links

All generated public URLs are saved into:

uploaded_links.txt

This file can later be used for:

* database imports
* species records
* media linking
* testing

Running the Script

Navigate to the uploader folder:

cd "C:\path\to\superbase uploader"

Run:

python upload_media.py

Output Example

Starting uploader...

Bucket already exists: species_images
Bucket already exists: species_videos

Deleting existing files from bucket: species_images
Deleting existing files from bucket: species_videos

=== UPLOADING IMAGES ===
Uploaded: image1.webp

=== UPLOADING VIDEOS ===
Uploaded: video1.mp4

Saved links to: uploaded_links.txt

Purpose in the Project

This uploader was created to improve the media workflow for the Species Database App by:

* simplifying bulk uploads
* reducing manual media management
* improving storage organisation
* supporting compressed web media formats
* preparing media for integration into the frontend application

It also supports future scalability by allowing large species datasets to be uploaded consistently and efficiently.