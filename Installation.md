Qrater can be installed on a personal computer for the local use
of a single rater, or in a server or centralized computer cluster to be
accessible by a team of raters simultaneously.

# Before

## Docker Compose

Qrater is built as a multi-container Docker application.
That is, a set of containers linked together that each fulfill a
separate function.
It makes use of a [MySQL dataset](https://hub.docker.com/_/mysql/)
and a [Redis backserver](https://hub.docker.com/_/redis/) connected to a WSGI
HTTP server containing the [Flask](https://flask.palletsprojects.com/en/2.0.x/)
application that is Qrater.

[Docker Compose](https://docs.docker.com/compose/) is a tool specifically
designed for multi-containers applications.
It allows to configure the application's services easily with a YAML file,
and creating and running them with a single command.

Most Windows and Mac users have it installed already,
as it is bundled together with Docker Desktop.

Linux users, on the other hand, have to install it separately:

```
# Download current stable release
sudo curl \
-L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" \
-o /usr/local/bin/docker-compose

# Make the binary executable
sudo chmod +x /usr/local/bin/docker-compose
```

For detailed instructions or alternative install options if you do not have
super user permissions, check
[Docker's install documentation](https://docs.docker.com/compose/install/).

## E-mail features

Qrater includes some features where it can send out e-mails to its raters and
its administrator(s).
This functionality is implemented with
[Flask-Mail](https://pythonhosted.org/Flask-Mail/).
To make use of it, an e-mail account needs to be set up.

Any e-mail account from any of the major services or from a private domain
can be used by setting the appropriate information
(i.e. server address, port, TLP, etc.) in Qrater's environmental variables file
`qrater.env`.

Although the administrator's personal e-mail can be used for this,
if there is a concern of security about putting a personal account's password
in the configuration, I recommend creating a specific separate e-mail account
only for this purpose.

You might need to enable the access of "Less secure apps"
with your e-mail provider.

# Set-up

Whether Qrater is going to be install on a personal computer for local use
(either by a single rater or by several at different times on the same computer),
on a computer cluster or a server that is going to be accessible by ssh,
the configuration steps are going to be the same.

The computer that will hold the Qrater containers will be referred as `HOST`,
while the computer that will access remotely will be each a `CLIENT`.

## Repository

There is a git repository that has all of the necessary files to build
and configure the multi-container application.
Clone this repository in `HOST`,
and move inside it for the rest of the configuration.

```
git clone https://github.com/soffiafdz/Qrater.git; cd Qrater
```

## Password files

For security reasons, sensitive information is treated separately from the
rest of the configuration.

In the `compose.yaml` that manages the docker services configuration,
the passwords are read from distinct untracked text files and managed as
[_secrets_](https://docs.docker.com/engine/swarm/secrets/).
This data is securely transmitted only to those containers that
need access to it, and encrypted during transit and at rest.

Qrater installation will expect two secrets in the form of two `txt` files:
1. `db-password.txt` must contain (as its first and only line)
the MySQL database password:

```
echo "aPasswordOfYourChoice" > db-password.txt
```

2. `mail-password` contains the password for the e-mail that Qrater will use:
- As with the database password, save it as the first and only line:

```
echo "eMailPassword" > mail-password.txt
```

* If you are not going to use the e-mail features and thus not setting up any
e-mail account, you can leave the file empty; *but it must exist*:

```
touch mail-password.txt
```

## Environment variables

While the configuration of the services that compose Qrater is done in the
`compose.yaml` file, the Flask web-app itself is configured by environment
variables.

Qrater will look for these environment variables in a file called
`qrater.env`.
The environmental variables that need to be set are:
* `SECRET_KEY`:
    * A passphrase or password that will serve as a cryptographic key
    for generating signatures and/or tokens.
    * This is specified by the administrator,
    it can be a series of random alphanumeric characters.
* `ADMINS_MAIL`:
    * The administrator's e-mail; Qrater will use this e-mail to send logs and
    the traceback when an error occurs.
    * To enable this functionality, an e-mail account must also be setup.
* `MAIL_USERNAME`:
    * Qrater's e-mail account username (everything before the @).
* `MAIL_SERVER`:
    * Qrater's e-mail outgoing mail server name.
    * Pre-filled for a gmail account.
* `MAIL_PORT`:
    * Qrater's e-mail port number for outgoing mails.
    * Pre-filled for a gmail account.
* `MAIL_USE_TLS`:
    * Whether to use or not TLS encryption.
    * Pre-filled for a gmail account.
* MAIL_USE_SSL:
    * Whether to use or not SSL encryption.
    * Pre-filled for a gmail account.

A template file `qrater.env.template` is included in the repository with
the required variables, and some of them pre-filled for the use of a gmail
e-mail account.
Input (and modify if necessary) the required information and save the file as
`qrater.env`.

# Running the containers

Once the configuration and set-up has been completed, all of the containers
can be launched together with a single command:

```
# This command must be run from inside the repository
# The --detach option will run the containers in the background

docker-compose up --detach
```

After this, Qrater will be up and running on port `8080` of `HOST`
ready to be accessed from the browser.

![Welcome](images/welcome_cropped.png?raw=true)
