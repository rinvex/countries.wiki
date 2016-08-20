Using this package is pretty easy, and straightforward. It provides you with few simple and intuitive API.

First you need to import `Rinvex\Country\Models\Country` class in your file, then you can use any of the `Country` class methods, as follows:
```php
use Rinvex\Country\Models\Country;
```

The `find` method finds a country by it's ISO 3166-1 alpha-2, and returns an array of first result:
```php
$egypt = (new Country)->find('EG');
```

The `findBy` method finds a country by one of it's attributes, and returns an array of first result:
```php
$usa = (new Country)->findBy('capital', 'Washington D.C.');
```

The `findAll` method finds all countries, and returns a collection of all results:
```php
$countries = (new Country)->findAll();
```

> **Note:** All `find*` methods have an optional parameter for retrieved columns/attributes, see the following example:

Retrieve only `name`, `demonym`, and `currency` attributes of "Japan":
```php
$japan = (new Country)->find('JP', ['name', 'demonym', 'currency']);
```
