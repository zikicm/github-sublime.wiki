# This page explains the required setup for the development.

## npm:
We use node and npm in our project for server dependencies. They have to be installed in order to support further steps.

## Bower:
We use bower for handling of our client dependencies. It must be installed in order that further steps work. (Note: It requires node and npm installed).

## GitHub:
In order to enable scripts which automatically update the required libraries, you should add **executable** script named **post-merge** to your .git/hooks/ folder. The content of that script should be the following:

    #!/bin/sh
    ./hooks/post-merge.sh