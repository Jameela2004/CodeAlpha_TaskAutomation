# CodeAlpha_TaskAutomation
Python File Organization Automation Project
import os
import shutil

source_folder = "TestFiles"

file_types = {
    "Images": [".jpg", ".jpeg", ".png"],
    "Documents": [".pdf", ".docx"],
    "Audio": [".mp3", ".wav"],
    "Videos": [".mp4", ".mkv"],
    "Text": [".txt"]
}

if not os.path.exists(source_folder):
    os.makedirs(source_folder)

for file in os.listdir(source_folder):

    file_path = os.path.join(source_folder, file)

    if os.path.isfile(file_path):

        extension = os.path.splitext(file)[1].lower()

        for folder, extensions in file_types.items():

            if extension in extensions:

                destination = os.path.join(
                    source_folder, folder
                )

                os.makedirs(destination, exist_ok=True)

                shutil.move(
                    file_path,
                    os.path.join(destination, file)
                )

                print(file, "moved to", folder)
                break

print("File organization completed!")
