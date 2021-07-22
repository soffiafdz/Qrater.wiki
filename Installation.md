Qrater can be installed on a personal computer for the local use of a single rater, or in a server or centralized computer cluster to be accessible by a team of raters simultaneously.

# Before

## Docker Compose

Qrater consists on a set of containers (MySQL 8, and Redis 6) linked to the Flask application. To easily run and manage the containers together, Docker Compose is needed. Most Windows and Mac user have it already, as it is installed together with Docker Desktop. For Linux users, its separate installation is required.

## E-mail

For some Qrater functionalities it is necessary to set up an e-mail account that will be used by the application to send information/forms to its users (e.g. password restoration) and its administrator (logs and traceback when an error occurs).

You can use your own personal e-mail account or, if you feel uncomfortable inputting your own password, create a new one just for this purpose.

An e-mail from any service can be used for this by setting the appropriate information (i.e. Server address, Port, TLP, etc.) in the Qrater's environmental variables in qrater.env. The settings for a gmail account are pre-set up by default; if your account is from gmail you only need to input that account's username; see below).