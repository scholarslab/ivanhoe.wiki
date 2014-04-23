WordPress has a set of coding standards to ensure codebases follow certain guidelines. Think of it as the MLA, Chicago, whatever-your-discipline-uses-for-writing-and-footnotes for code. There is an automated tool for checking conformance with these standards called [CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer). 

## Installation

Follow the directions on the the [CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) website for installation. I used the instructions for [Composer](http://getcomposer.org/):

```shell
$ composer global require 'squizlabs/php_codesniffer=*'
```

I also had to set the `PATH` variable to include composer's `bin` directory in my `.bash_profile`:

```shell
export PATH=~/.composer/vendor/bin:$PATH
```

After that, I added the [WordPress-Coding-Standards](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards) to the available standards:

```shell
$ git clone git://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards.git ~/.composer/vendor/squizlabs/php_codesniffer/CodeSniffer/Standards/WordPress
```

## Running the Report

In the main project directory, you can generate a report using the `phpcs` utility:

```shell
$ phpcs -p -s -v --standard=WordPress
```

This will generate a text file, but you may also want to redirect the output to have a better view of what's going on.

```shell
$ phpcs -p -s -v --standard=WordPress > report.txt
```