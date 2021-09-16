The dashboard is the main window and landing page of Qrater.

# Welcome

The first time accessing Qrater,
the dashboard will show a welcome message inviting the user to log in
or create an account.

![LandingPage](images/welcome_login.png?raw=true)

After the rater has logged in, if there are no public datasets loaded,
the message will change prompting the rater to upload some data.
Private datasets to which the logged in rater do not have access
will not appear.

![LandingPage](images/welcome_nodata.png?raw=true)

# Dataset cards

When there area loaded datasets, all of the public and the private ones to
which the logged in rater has access will appear in a separate card.

The dataset cards show the most important information about the dataset
while giving the rater access to the different features of Qrater.

![Dashboard](images/dashboard.png?raw=true)

The dataset card has the following elements:
- Progress bar
- Title
- Table buttons
- Rating filters
- Rate button

## Progress bar

At the top of the dataset card, there is progress bar that shows the
proportion of the images that are rated.
The bar is also color coded, showing in green the proportion of 'Pass' images,
'Warning' images are shown in yellow, and 'Fail' in red.

## Title

The title of the card is the name of the dataset.
Clicking on it redirects to the [link to] Edit menu for that specific dataset.

A private icon next to the name indicates that the dataset has restricted
access.

## Table buttons

Under the title of the card, there are two buttons that present the number of
loaded images in the dataset (left button) and the number of images that have
been rated (right button).

Each button will redirect to a [link to] detailed table with further
information for the images and their ratings.

## Rating filters

In the middle of the card, there are separate colored buttons that show the
number of images with each rating.
Clicking on each of this will open the [link to] rating window,
showing only the images with that selected rating.

Filtering only the 'Pending' images, allows a quicker rating where after
applying a rating to an image, the next one will automatically present next.

## Rate button

Finally, the rate button will redirect the user to the conventional [link to]
rating window.

All of the loaded images of the dataset will appear, independently if they
have been rated or not.

# All raters

When no one is logged in, the dashboard will present all of the **public** loaded
datasets, with the accumulated information of all the raters.
After logging in, the information will be specific to the logged in rater.

Qrater was built with collaboration in mind. There is an 'All Raters' mode
that allows re-enabling displaying the information of the ratings given
by all of the raters who have access to the datasets.

![AllRaters](images/all_raters_banner.png?raw=true)

This mode can be enabled by the menu under the rater's username on the
upper right side of the banner.

![AllRaterMenu](images/all_raters_menu.png?raw=true)
