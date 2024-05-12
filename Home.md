# WebServ

Manage your server from anywhere.  

WebServ allows you to access your *nix server from the web so you don't need to install any display server.

Navigate the wiki tith the sidebar on the right.

## Getting Started

Here are the steps you need to get it running.

First, generate your personal tokens with this command :  
```bash
$ npm run gensecrets
```

This will generate the tokens used for security.

Next, start the `genconfig.sh` file :  
```bash
$ sudo sh genconfig.sh
```

This will add a `webserv` group and create a file that allows to use your server credentials to login.

Add the users you want to allow distant access to that group :  
```bash
$ sudo usermod -aG webserv {my_user}
```

> Replace {my_user} with an actual user

Finally, start WebServ with :  
```bash
$ npm run dev
```

## Note

This project is a WIP and is not finished, be aware that some bugs can occur.
