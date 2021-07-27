Once the Docker services have been set-up and are running,
Qrater is ready to be accessed and used in port `8080` of `HOST`.

![LandingPage](../assets/welcome_cropped.png?raw=true)

# Local access

If the user is accessing Qrater from `HOST`
(i.e. the same computer where the services are running),
there is nothing else to be done.
The docker service that contains Qrater will be accessible by port `8080`.
In order to access this port of the current computer (or localhost),
just open a browser and enter `localhost:8080` in the address bar.

# Remote access

Qrater is most useful when it is running on a centralized server or computer
cluster that can be accessed by different `CLIENT` machines at the same time.

## SSH port forwarding

If you have remote access by ssh to the computer that is running Qrater,
you can access it from a remote computer by creating a tunnel between them
that will link the `8080` port of `HOST` where Qrater is running to one of the ports
of your local computer (`CLIENT`).

### Linux or Mac

In your Linux/Mac computer, you can create this tunnel between the ports `8080`
of `CLIENT` and `HOST` with the `-L` option of the `ssh` command:

```
ssh -L 8080:127.0.0.1:8080 <YOUR_USERNAME>@<NAME_OF_HOST_COMPUTER>
```

Once the connection is made, open a browser on your Linux or Mac `CLIENT`
and enter `localhost:8080` in the address bar.

### Windows

#### Integrated OpenSSH

Although Windows did not use to have an SSH client, since 2015 it now has an
integrated OpenSSH client.
If your Windows installation is up to date, it should be already enabled.

If it is not,
[follow these instructions](https://www.howtogeek.com/336775/how-to-enable-and-use-windows-10s-built-in-ssh-commands/)
to enable it before proceeding.

Open a PowerShell window, (right-click the Start button, or press Windows + X and choose "Windows PowerShell"),
and create the tunnel between a port (`8080` in this case) in your machine to the
port `8080` of `HOST` with the `-L` option of ssh:

```
ssh -L 8080:127.0.0.1:8080 <YOUR_USERNAME>@<NAME_OF_HOST_COMPUTER>
```

Once the connection is made, open a browser on your Windows `CLIENT`
and enter `localhost:8080` in the address bar.

#### Third-party clients

If you cannot or do not want to use the integrated OpenSSH client,
you should also be able to create the tunnel with
[PuTTY](https://www.putty.org/) or
[MobaXterm](https://mobaxterm.mobatek.net/).
Follow their respective documentations.
