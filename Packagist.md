[](https://packagist.org/)

## Getting Started

### Define Your Dependencies
Put a file named `composer.json` at the root of your project, containing your project dependencies:
```
{
    "require": {
        "vendor/package": "1.3.2",
        "vendor/package2": "1.*",
        "vendor/package3": "^2.0.3"
    }
}
```
For more information about packages versions usage, see the [composer documentation](https://getcomposer.org/doc/01-basic-usage.md#package-versions).

### Install Composer In Your Project

### Install Dependencies
Execute this in your project root.
```
php composer.phar install
```