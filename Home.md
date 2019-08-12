Welcome to the shUnit wiki!

shUnit is a simple script for testing you shell code.
To get started clone this repository and add both `shUnit` and `assert.sh` to your path.

To verify if you did it correctly execute the following `shUnit -v` If the above doesn't work than you haven't installed shUnit in your path.

To get started make a simple directory called `test` or something other that you like.
Next `cd` into the directory and make these files

```bash
#!/bin/bash
# Filename: app.sh
if [[ "$1" == "--echo" ]]; then
   echo "$1"
elif [[ "$1" == "--add" ]]; then
   touch $2
elif [[ "$1" == "--del" ]]; then
   rm $2
fi
```

The file above is a simple script to either echo something to the screen create or delete a file.
Lets test if it works

```bash
# app test echo
# Filename: echo.shUnit

function Test_echo_hello {
   AssertEquals "hello" "$(./app.sh --echo hello)" 
}

function Test_echo_hi {
   AssertEquals "hi" "$(./app.sh --echo hi)" 
}

function Test_echo_empty {
   AssertEquals "" "$(./app.sh --echo)" 
}

function Test_echo_multiargument {
   AssertEquals "hello hi" "$(./app.sh --echo hello hi)" 
}
```

When running the above unit test you should see something like this

```bash
```