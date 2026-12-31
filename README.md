andrewrothstein.prometheus_jmx_exporter
=========
![Build Status](https://github.com/andrewrothstein/ansible-prometheus_jmx_exporter/actions/workflows/build.yml/badge.svg)

Installs the prometheus jmx exporter javaagent [jar](https://repo1.maven.org/maven2/io/prometheus/jmx/jmx_prometheus_javaagent/)

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.prometheus_jmx_exporter
  src: https://github.com/andrewrothstein/ansible-prometheus_jmx_exporter.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-prometheus_jmx_exporter/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.prometheus_jmx_exporter
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.prometheus_jmx_exporter
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
