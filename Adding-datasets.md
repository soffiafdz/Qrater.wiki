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
images that it will contain. 

Qrater supports `.png` and `.jpg` image files.

![uploadMenu](images/upload.png?raw=true)

Depending on the size of the upload, Qrater might complete the task in
the background. A notification that your dataset was created with your
selected privacy mode and a progress bar will both appear in the
dashboard.

![uploadProgress](images/upload_progress.png?raw=true)

There is a limit of uploads of 1 GB. If your dataset is big enough that
the size of its images surpasses this limit you won't be able to upload
all of its images in this menu.

You can [add more images](Editing-a-dataset#add-more-images) at a later
point or, if you have access,
[preload them](#preloading-images) from within `HOST`.

## Private datasets

When you will be working on a dataset that you don't want other raters to
access, you have the option to upload your dataset as __private__.

![uploadPrivate](images/upload_private.png?raw=true)

NOTE: The uploaded images are still going to be saved into the repository
where Qrater is contained. This means that **the administrator
(and any user who have access to this location) will still be able to view
those files.** Keep This in mind before loading sensible data. 

This time the notification will state that the recently created dataset is __private__,
and a special icon will appear next to its name.
Only the creator will have access to view and rate these images.
You can [add more allowed viewers](Editing-a-dataset#privacy) later in the edit menu.

![uploadPrivateProgress](images/upload_private_progress.png?raw=true)

# Preloading images

If you are dealing with datasets big enough to excess the size limit of
the upload method, it might be preferable to copy the files directly from
within `HOST` and later load them from Qrater.

To preload a dataset this way, the user must have writing permissions to
where the Qrater repository is installed in `HOST`.
Qrater will read and treat every subdirectory of the directory
`datasets` as a potential dataset to be loaded.

Note: Due to Docker restrictions, **these image files must be copied**.
Links and symlinks are extremely unreliable and probably will not be treated
correctly.

From the browser, under the "Datasets" dropdown menu, the "Load
Dataset" link will redirect you to the form to load the available
datasets in the system.

![loadEmpty](images/load_menu_empty.png?raw=true)

If the rater (or the administrator if the users don't have access to Qrater's
installation) has copied the images' directories to this location,
they will appear under this menu.

```
pwd
> /Qrater/datasets

ls
> MyPreloadedDataset    MyOtherDataset
```

![loadOptions](images/load_menu_options.png?raw=true)

Sometimes, it is useful to have yout images separated into distinct;
subdirectories to differentiate scanning locations, cohorts, sessions,
or other relevant information.

![loadSubdirectoriesExample](images/load_subdirectories_example.png?raw=true)

Qrater will treat the parent directory under `datasets` as the whole dataset and
will walk through all the subdirectories to read the available images.
This can be useful for [setting up filtering information](Editing-a-dataset#labels).

![loadOther](images/load_other.png?raw=true)

Similarly to when uploading a new dataset, after selecting a dataset from the menu,
you will be redirected to the dashboard with a notification saying that the dataset
has been created and the progress bar of the loading.

![loadProgress](images/load_other_after.png?raw=true)

## Private datasets

By default, all loaded datasets will be created as __open__. 
You can [change them to private](Editing-a-dataset#privacy) later.

For security reasons, if other raters try to load a dataset that has been loaded as
private, they will be shown a legend that the dataset has been already loaded and
won't be allowed to continue.

![loadPrivate](images/load_noaccess.png?raw=true)

# Linking existing data

Qrater was born due to the necessity of doing QC on literal hundreds of thousands of images.
Although the SQL dataset and jQuery DataTables seems to be able to support this amount
of data without crashing or being extremely slow.

When dealing with these many images, uploading in separate batches is completely unreasonable.
If you are loading your data to Qrater's `HOST` by copying it from an external drive or moving
it straight from your processing pipeline, the previous process can fit your needs. 

Nonetheless, if you already have the QC images in a particular location of `HOST`
(like assigned drives or spaces inside a computer cluster) where moving the data is not
an option, having to copy it (and thus duplicating) it can be very unpractical. 

For these particular cases, this third method where you link existing directories in `HOST` 
as volumes inside Docker might be the best option.
Although it can be pretty convenient to have your datasets loaded this way, 
because it consists of essentialy recreating the Docker services with a modified configuration,
this method is quite technical and should only be performed by the administrator.

## Compose override

The first step is to mount the directory containing the data as a volume inside the container.
For this, the administrator has to override the original compose YAML file. 
In the Qrater repository, there is a file called `compose.override.yaml.template` that you can edit.
To add a new directory, you will append a line with the absolute path to the original data
(`/vault/prevad_qc` in this case) and mount it to 
`/home/qrater/app/static/datasets/preloaded/<DATASET_NAME>` in the template.
After putting in all of the datasets to mount, save it without the `.template` suffix.

![composeOverride](images/load_compose.png?raw=true)

## Rebuild the Flask service

Now that the override to the compose YAML file is changed and saved, you have to recreate the Flask service.

```
# From within Qrater installed repository, run:
docker-compose up --no-deps --detach flask
```
This command will recreate *only* the flask service (the one that contains Qrater) with the new configuration.
It will take around 2-3s and should not interrupt the application.

## Loading the data

Once the service has been recreated, Qrater should be able to locate the files and you can load the dataset
as if you had copied them yourself in the "Load Dataset" menu.

![loadPreloaded](images/load.png?raw=true)