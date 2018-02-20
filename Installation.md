How to install the blz language for various operating systems

## Already Installed?

You can update blz by running `blz-update`

## Windows

1.) Install the Java [JRE](http://www.oracle.com/technetwork/java/javase/downloads)

2.) Add the Java bin folder to your PATH ([help from oracle](https://www.java.com/en/download/help/path.xml))

3.) Download the blz-ospl project from github

4.) Add the bin folder to your PATH

5.) From the command line, run

`blz ExampleCode.blz`

## MacOS and GNU/Linux (UNIX-like)

### Option 1 (installation script)
Use the installation script available [here](http://blazingk.in/install_blz.sh). (Always read scripts you download before running them).

### Option 2 (manual)

1.) Install Java

2.) Clone the blz-ospl project from github

3.) Add the blz-ospl 'bin' folder to your path

`echo 'export PATH=$PATH:INSTALLDIRECTORY/bin' >> ~/.bashrc`

Where INSTALLDIRECTORY is the directory where you saved blz-ospl

4.) Reload your bash profile

`. ~/.bashrc`

5.) From the terminal, run

`blz ExampleCode.blz`