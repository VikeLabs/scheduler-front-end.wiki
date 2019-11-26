# How to set up the scheduler front-end development environment

This guide outlines how to install node and npm, clone the repository, and optionally install and configure Visual Studio Code

### Table of Contents

Required:
* [Node](#Node)
* [Clone](#Clone)

Optional:
* [VSCode](#VSCode)

### Node
Install Node for your opperating system
* [Windows](#Windows)
* [Mac](#Mac)
* [Linux](#Linux)
#### Windows

_If you already have node and npm installed skip to [Cloning](#Clone) the repo

1. Go to https://nodejs.org/en/download/ and download the `lts` Windows Installer (.msi)

![](https://i.imgur.com/a81lD03.png)

2. Run the installer

3. Follow the prompts in the installer (Accept the license agreement, click the NEXT button a bunch of times and accept the default installation settings).

4. Make sure to install npm 

![](https://i.imgur.com/rAP9NWP.png)

5. Restart your computer

6. Open a terminal and run `node -v` and `npm -v` both should display the latest versions

#### Mac
TODO

See: https://www.webucator.com/how-to/how-install-nodejs-on-mac.cfm

#### Linux 

TODO

See: https://linuxize.com/post/how-to-install-node-js-on-ubuntu-18.04/

### Clone
0. [Add an SSH key to github](https://help.github.com/en/enterprise/2.18/user/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) if you haven't already

1. Clone the repository git@github.com:VikeLabs/scheduler-scraper.git

2. Open your terminal or command prompt in the repository 

3. Run `npm install` or `npm i` to install the project dependencies (this may take a couple minutes)

4. Start the local development server with `npm start`

## VSCode

Using Visual Studio Code is optional by highly recommended because it has many useful features such as intellisense and automatic code formatting.

1. [Download](https://code.visualstudio.com/download) and install VSCode

2. Open the Extensions menu on the left sidebar

![Extensions](https://i.imgur.com/6AurSQl.png)

3. Search for and install the following extensions:

* ESLint
* Prettier
* Bracket Pair Colorizer 2
* GitLens — Git supercharged (optional)

4. Open the VSCode setting menu (`ctrl + ,` on windows)

5. Search for "format on save" and make sure it's enabled

![format](https://i.imgur.com/zGN54oX.png)

6. Search for "eol" and make sure it's \n or lf

![eol](https://i.imgur.com/mQ95Ij2.png)

7. Open the setting json

![json](https://i.imgur.com/tk0mH5C.png)

8. Add the following to the end of the json and remove any duplicate keys

```json
"editor.formatOnSave": true,
"eslint.autoFixOnSave": true,
"eslint.validate": [
    "javascript",
    "javascriptreact",
    {
        "language": "typescript",
        "autoFix": true
    },
    {
        "language": "typescriptreact",
        "autoFix": true
    }
],
"[javascript]": {
    "editor.formatOnSave": false,
},
"[javascriptreact]": {
    "editor.formatOnSave": false,
},
"[typescript]": {
    "editor.formatOnSave": false,
},
"[typescriptreact]": {
    "editor.formatOnSave": false,
},
```

### Congrats you're now set up and ready to go

