## Setting Variables

* export WORKAREA := $(shell dirname $(realpath $(lastword $(MAKEFILE_LIST))))


## Examples of Using Python with make utility
#### 1: Invoking Python script with user command line inputs
`run:` <br>
    `python manage.py runserver --host $(HOST) --port $(PORT)`

`$ make run HOST=127.0.0.1 PORT=8000`




# References:

* [Setting Variables](https://ftp.gnu.org/old-gnu/Manuals/make-3.79.1/html_chapter/make_6.html)