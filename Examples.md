# Examples of `ls0` usage

# `ls -alRt`

What you wish `ls` would do --- long list all files, newest first, regardless of which directory.

    ls0 -atR | xargs -0 ls -ldU
