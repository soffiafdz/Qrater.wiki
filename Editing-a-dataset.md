Once a dataset has been created and filled with images to QC, the rater might want to do some modifications to it.

# Edit menu

![editMenu](images/edit.png?raw=true)

The third link of the "Datasets" dropdown menu in the navigator will redirect
to this page.
Here, the rater can modify the datasets to which they have access.

The changes that can be done to a dataset are:
- Rename it
- Add sorting/filtering information
- Change its privacy settings
- Add more images
- Delete it

# Selecting a dataset

Before making any changes, the first step is to specify which dataset you
are going to edit.
Clicking the select form at the top of the page will display the datasets to
which you have access, and thus can edit.

![editSelect](images/edit_select.png?raw=true)

Specifically, these are:
* Open datasets
* Datasets you have created
* Datasets where the creator has granted you access

# Renaming

The first field of the edit menu is where you can declare a new name for
the dataset.
If you are changing the dataset's name, just write it in.

![editRename](images/edit_rename.png?raw=true)

You can press the update button if this is the only change that you are going
to do.

![editRenameAfter](images/edit_rename_after.png?raw=true)

Leaving this form empty will leave the dataset's name unchanged.

# Labels

Sometimes when doing QC it can be useful to only review a certain subset of the
images, specifically when one is working on datasets of thousands of images.
Parsing through only the images of a specific participant, seeing all of the
baseline scans, or just wanting to review a specific kind of QC image,
all of these can be done by adding labels to the dataset.

This extra information can be extracted from the name of the image or
if the dataset was preloaded and the images are organized in directories,
the name of a parent directory with the use of [Javascript RegEx (Regular Expressions)](https://regexr.com/).
On each of the label forms, after putting in a RegEx, clicking on the button
on the right will test it on a subset of the images and show you the potential
results.

## Image Type

The first label field is used for the type of QC image.
When working with MRI, it is not unusual to have datasets comprised of multiple sequences from the same subject
(e.g. T1w + BOLD or T1w + T2 + FLAIR).
Even when working on a single type of image, processing pipelines can also
output several different kinds of images
(segmentation, classification, registration, etc.).
This field can be used to categorize images by these distinctions.

In the following example, the image type is being extracted from the name of
the image: all the characters between `qc_` and the first occurrence of
`_sub-` followed by a digit.

![editLabelType](images/edit_type_label.png?raw=true)

## Subject

A very common label that will be present in most datasets is the subject label.
It is extremely common to work with data from more than one participant.
In the example, the subject is extracted as a string consisting of a 7 digits
following the `sub-` prefix.

![editLabelSub](images/edit_sub_label.png?raw=true)

## Session

Similar to filtering all the images from the same subjects,
the session information allows to subset the images of a single
timepoint (e.g. baseline).
For this example, the session information comes from a string consisting of
either `EN`,` FU`, or `BL` followed by 0 or more digits.

![editLabelSess](images/edit_sess_label.png?raw=true)

## Cohort

Other times, there might be other kind of information that can be used for
grouping the images.
This field might be useful when dealing with images from different scanning
locations, different scanners, or different grouping label
(e.g. healthy controls vs clinical sample).

In this example dataset, the images were loaded in different directories
depending on the strength of the scanner (1.5T or 3T).
The REGEX looks at the complete path, which makes it possible to get
information from the parent directories of the image.
This one specifically looks for either
one digit or one digit, a `.` and another digit prepending a `T`;
because the information is in a directory, the regex looks for this pattern
only after `/`.

![editLabelCohorth](images/edit_cohort_label.png?raw=true)

# Privacy

# Add more images

# Delete

