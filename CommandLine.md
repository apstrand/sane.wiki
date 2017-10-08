# macOS


Watch a directory and run command without arguments, useful to trigger e.g. rsync

    fswatch . -o | xargs -n 1 -I{} rsync -avP . $url
