import os
import shutil

# Source and destination directories
source_folder = '/path/to/source_folder'
destination_folder = '/path/to/destination_folder'

# Ensure the destination folder exists
os.makedirs(destination_folder, exist_ok=True)

# Iterate through all files in the source folder
for filename in os.listdir(source_folder):
    if filename.lower().endswith('.jpg'):
        src_path = os.path.join(source_folder, filename)
        dest_path = os.path.join(destination_folder, filename)
        shutil.move(src_path, dest_path)
        print(f"Moved: {filename}")
