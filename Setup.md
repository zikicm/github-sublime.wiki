# This page explains basic required setup for development.

## Bower:
We use bower for handling of our dependencies. It must be install in order that further steps work. (Note: It requires node and npm installed).

## GitHub:
In order to enable scripts which automatically update the required libraries, you should add **executable** script named **post-merge** to your .git/hooks/ folder. The content of that script should be the following:

    #!/bin/sh
    ./hooks/post-merge.sh