## Config (ini) files

A small Reference Class for managing configuration files, formatted like INI files in Windows.  
See [effbot's configparser](http://effbot.org/librarybook/configparser.htm) and [python's configparser] (http://docs.python.org/release/2.6.8/library/configparser.html) for inspiration.

### An example configuration

```
# this is a comment - dropped when we read the file
[lib_path]
user=ben
system=/Library/Frameworks/R.framework/Versions/3.0/Resources/library
[uri]
github=https://github.com/
# comments can go anywhere
pressherald=http://www.pressherald.com/
[flavors]
liver=blech
toast=mmm
```

### Read the configuration

```r
x <- Configurator("my-config")
```

### Get and set configuration values

```r
# get config values by specifying the section and name
x$get('uri', 'github')

# get one that may or may not be present, provide a default
x$get('flavors', 'cake', default = 'yum')

# set a config value (possibly overwriting an existing one or making a new section)
x$set("dogs", "big", "Howard")
```