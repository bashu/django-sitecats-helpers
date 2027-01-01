# django-sitecats-helpers

> [!WARNING]
> **This package is deprecated.** Its helpers are now part of [django-sitecats](https://github.com/idlesign/django-sitecats) itself, starting with version 1.4.0.
>
> To migrate:
>
> 1. Upgrade: `pip install "django-sitecats>=1.4.0"`.
> 2. Replace `sitecats_helpers.admin` with `sitecats.admin` in your imports.
> 3. Remove `sitecats_helpers` from `INSTALLED_APPS`.
> 4. Uninstall this package: `pip uninstall django-sitecats-helpers`.

[![PyPI version](https://badge.fury.io/py/django-sitecats-helpers.svg)](https://badge.fury.io/py/django-sitecats-helpers)
[![Python versions](https://img.shields.io/pypi/pyversions/django-sitecats-helpers.svg)](https://pypi.python.org/pypi/django-sitecats-helpers/)
[![Django versions](https://img.shields.io/pypi/djversions/django-sitecats-helpers.svg)](https://pypi.python.org/pypi/django-sitecats-helpers/)
[![Tests](https://github.com/bashu/django-sitecats-helpers/actions/workflows/test.yml/badge.svg)](https://github.com/bashu/django-sitecats-helpers/actions/workflows/test.yml)

django-sitecats-helpers makes it easier to work with admin pages of models associated with [django-sitecats](https://github.com/idlesign/django-sitecats) categories.

Authored by [Basil Shubin](http://github.com/bashu) (who is available for freelance/contract work), inspired by [django-taggit-helpers](https://github.com/mfcovington/django-taggit-helpers)

## Installation

First install the module, preferably in a virtual environment. It can be installed from PyPI:

```shell
pip install django-sitecats-helpers
```

## Setup

First make sure the project is configured for [django-sitecats](https://github.com/idlesign/django-sitecats).

Then add the following settings:

```python
INSTALLED_APPS += ("sitecats_helpers",)
```

## Usage

### CategoryCounter

Display (and sort by) number of categories associated with objects.

```python
from django.contrib import admin

from sitecats_helpers.admin import CategoryCounter


class MyModelAdmin(CategoryCounter, admin.ModelAdmin):    # CategoryCounter before ModelAdmin
    list_display = (
        ...
        'category_counter',
    )
```

### CategoryListFilter

Filter records by categories for the current model only.

```python
from django.contrib import admin

from sitecats_helpers.admin import CategoryListFilter


class MyModelAdmin(admin.ModelAdmin):
    list_filter = [CategoryListFilter]
```

### CategoryStackedInline

Add stacked inline for categories to admin.

```python
from django.contrib import admin

from sitecats_helpers.admin import CategoryStackedInline


class MyModelAdmin(admin.ModelAdmin):
    inlines = [CategoryStackedInline]
```

### CategoryTabularInline

Add tabular inline for categories to admin.

```python
from django.contrib import admin

from sitecats_helpers.admin import CategoryTabularInline


class MyModelAdmin(admin.ModelAdmin):
    inlines = [CategoryTabularInline]
```

## Contributing

If you like this module, forked it, or would like to improve it, please let us know!
Pull requests are welcome too. :-)

## License

`django-sitecats-helpers` is released under the MIT license.
