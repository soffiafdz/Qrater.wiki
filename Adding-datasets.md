A crucial step for being able to view and rate your images with Qrater
is to load them into the application.
Images are grouped and organized in **Datasets**.
These datasets can be
__open__ (accessible to all registered raters)
or __private__ (accessible only to the creator and selected raters).

There are three ways to create a new dataset with images to rate:
1. Upload the images files from the browser
2. Copy the images to a specific directory within `HOST` and load them
   in the application
1. Link an existing directory in `HOST` that can be loaded in the
   application

# Uploading images

This is the easiest and most accessible method to create a new dataset,
specially when accessing Qrater remotely.

In the navigation bar, under the dropdown menu "Datasets", the first
link, "Upload Dataset" will redirect you to the form from where to upload
a new dataset.

In this menu you can select a name for your new dataset (this name must
be unique), specify if it's going to be open or private and upload the
images that it will contain. Qrater support `.png` and `.jpg` image
files.

![uploadMenu](../assets/upload.png?raw=true)

Depending on the size of the upload, Qrater might complete the task in
the background. A notification that your dataset was created with your
selected privacy mode and a progress bar will both appear in the
dashboard.

![uploadProgress](../assets/upload_progress.png?raw=true)

There is a limit of uploads of 1 GB. If your dataset is big enough that
the size of its images surpasses this limit you won't be able to upload
all of its images in this menu. You can [add more images in the edit
menu] at a later point or, if you have access, preload them from within
`HOST`.

# Preloading images

If you are dealing with datasets big enough to excess the size limit of
the upload method, it might be preferable to copy the files directly from
within `HOST` and later load them from Qrater.

To preload a dataset this way, the user must have writing permissions to
where the Qrater repository is installed in `HOST`.
Qrater will read and treat every subdirectory of the directory
`datasets` as a potential dataset to be loaded.

Due to Docker restrictions, these image files must be copied. Links and
symlinks are extremely unreliable and probably will not be treated
correctly.

From the browser, under the "Datasets" dropdown menu, the "Load
Dataset" link will redirect you to the form to load the available
datasets in the system.

![loadEmpty](../assets/load_menu_empty.png?raw=true)

If the rater (or the administrator if the users don't have access to Qrater's
installation) has copied the images' directories to this location,
they will appear under this menu.

```
pwd
> /Qrater/datasets

ls
> MyPreloadedDataset    MyOtherDataset
```

![loadOptions](../assets/load_menu_options.png?raw=true)

When selecting a dataset to load, a legend will appear telling you how many
images the directory contains.

![loadNumber](../assets/load.png?raw=true)

Similarly to when uploading a new dataset, after loading the data from the menu,
a notification saying that the dataset has been created and the progress of
the loading will both appear in the dashboard.

![loadProgress](../assets/load_progress.png?raw=true)

Sometimes, the images are themselves separated into distinct subdirectories to
differentiate locations, cohorts, or other relevant information.

![loadSubdirectoriesExample](../assets/load_subdirectories_example.png?raw=true)

Qrater will treat the parent directory under `datasets` as the whole dataset and
will walk through all the subdirectories to read the available images.
[This can be useful for later loading filtering information].

![loadOther](../assets/load_other.png?raw=true)


