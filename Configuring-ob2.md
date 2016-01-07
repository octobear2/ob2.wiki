## Octobear 2&rsquo;s configuration system

There are 2 parts of ob2&rsquo;s configuration:

- `config.yaml` contains key-value pairs for configuring most of the important features in ob2. Values can be null, integers, strings, lists, or dictionaries (any type supported by YAML). The default values for these key-value pairs are [shipped with ob2](https://github.com/octobear2/ob2/blob/master/config/config.yaml).
- `functions.py` contains arbitrary Python code. This file is executed after ob2 has loaded. It allows you to add **hooks** to change the behavior of ob2.

A config directory contains these two files, `config.yaml` and `functions.py`, along with any other files you want to add. You can specify a list of config directories, in order to override defaults. For example, your list of config directories might contain:

- The defaults shipped with ob2 (these are always enabled)
- A config directory for your course, which defines your course's assignments and policies.
- A config directory specifically for local development or specifically for production use, which defines web server settings and security keys.

## Getting started

You should create a new Git repository to store your ob2 config, or just make a new directory in an existing repository. Create two new files in it:

**config.yaml**

```yaml
---
# My first ob2 config

course_name: "CS162: Operating Systems"
course_number: "CS162"
```

**functions.py**

```python
import logging

logging.info("My first ob2 config")
```

### Running ob2 with config directories

Config directories will be loaded in the following order:

1. The [default config directory that ships with ob2](https://github.com/octobear2/ob2/tree/master/config) is loaded (unless you delete it).
1. The environment variable `OB2_CONFIG_PATHS` is used to find more config directories. Multiple directories can be separated with a colon.
1. Any config directories specified by the command line arguments are loaded. You can specify config directories by adding `--config DIR` or `-C DIR` to ob2.

For now, I suggest you use option 3 and run ob2 with a config directory specified on the command line:

```shell
python -m ob2 --config ~/your_config_dir/
```

If everything worked correctly, ob2 should tell you that it loaded your config directory:

```
I[2016-01-07 14:32:39,750][ob2.config] Loading configuration from '/home/vagrant/src/config'
I[2016-01-07 14:32:39,765][ob2.config]   -> config.yaml loaded
I[2016-01-07 14:32:39,766][ob2.config]   -> functions.py loaded
I[2016-01-07 14:32:39,767][ob2.config] Loading configuration from '/home/vagrant/your_config_dir'
I[2016-01-07 14:32:39,811][ob2.config]   -> config.yaml loaded
I[2016-01-07 14:32:39,812][ob2.config]   -> functions.py loaded
I[2016-01-07 14:32:40,218][root] Hello world!
I[2016-01-07 14:32:40,219][root] My first ob2 config
```