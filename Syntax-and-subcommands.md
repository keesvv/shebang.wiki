### Main commands
Generally, to run Shebang, you usually type `shebang` into your terminal application followed by an enter.
To update shebang (it is recommended to do this frequently), type `shebang update` in the terminal. If this method doesn’t work for you (due to an invalid version of Shebang), you can manually update Shebang by re-running the install script described above.

### Installing a package
To install a Shebang package, you can type `shebang install <username>/<repository>`. If this process fails, the main cause could be because you are running an outdated version of Shebang. Follow the steps above if you would like to know how to update Shebang.

### # Removing a package
If you want to remove a package from your local files, type `shebang remove <package-id>` into the terminal. This will not only remove the files from the package itselves, but it will also attempt to unlink the symlinks created within the package installation process.