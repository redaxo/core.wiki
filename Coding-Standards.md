this styles are applied automatically using https://github.com/gharlan/redaxo_coding_standards

## All files

* Two spaces for indentation, no tabs
* Unix line delimiters (LF)
* UTF-8 without BOM
* Remove trailing whitespace
* Empty line at end of file

## PHP

### PHP Tags

* Start php code always with `<?php` (wrong: `<?` or `<?=`)
* No php-closing `?>` tag at end of file

### Naming Conventions

* **classes**: only lowercase with underscores, no camelCase, start with "rex_" (example: *rex_my_class*)
* **methods/functions/variables**: camelCase, no underscores (example: *doSomething*)
* **constants**: only uppercase, with underscores (example: *MY_CONSTANT*)

### Basics

```php
<?php

// single quotes for strings
$var = 'a string';

// spaces around binary operators ("=", "+", "."…) and after ","
$a = $b + $c;
$str = $str1 . $str2 . 'end';
$sub = substr($str, 0, 5);

// lowercase constants "null", "true" and "false"
$var1 = null;
$var2 = true;

// lowercase "array"
// spaces after "," and around "=>", but not around paranthesis
$arr1 = array($val1, $val2, $val3);
$arr2 = array($key1 => $val1, $key2 => $val2);

$arr3 = array(
  $key1 => $value1,
  $key2 => $value2,
  $key3 => $value3
);

// optional vertical alignment by spaces
$var      = $operand1 + $op2;
$otherVar = $op3      + $operand3;
$var3     = $op5      + $op6;

$array = array(
  $key      => $value1,
  $otherKey => $value2
);
```

### Control Structures

```php
<?php

// spaces before "(" and around binary operators ("&&", "||"…)
// no new line before "{"
if ($a || !$b) {
  // …
} elseif ($c) {
  // …
} else {
  // …
}

// many conditions
if ($condition1 && $condition2
  || $condition3 && $condition4
  || $condition5 && $condition6
) {
  // …
}

// spaces around "?", ":" and "?:"
$var1 = $condition ? $a : $b;
$var2 = $c ?: $d;

// spaces after ";"
for ($i = 0; $i < $count; ++$i) {
  // …
}

// spaces around "as" and "=>"
foreach ($array as $key => $value) {
  // …
}

// switch structure ALWAYS with default case
switch ($var) {
  case 1: doSomething1(); break;
  case 2: doSomething2(); break;
  default: doSomethingDefault();
}

// switch structure with exception in default case, when not required for algorithm
switch ($var) {
  case 1:
    doSomething1a();
    doSomething1b();
    break;
  case 2:
  case 3:
    doSomething2();
    break;
  default:
    throw new rex_exception('Unexpeced case ' . $var);
}

try {
  doSomething();
} catch (rex_sql_exception $e) {
  // …
} catch (rex_exception $e) {
  // …
}
```

### Classes / Functions

```php
<?php

// "{" in new line (for classes and methods)
class rex_my_class extends rex_parent_class
{
  // declare visibility for properties, don't use "var $variable"
  // spaces around "="
  private $value = null;

  protected
    $value1 = array(),
    $value2,
    $value3 = '';

  static private
    $staticValue1,
    $staticValue2;

  // declare visibility for methods
  // spaces after "," and around "="
  public function myFunction($param1, $param2 = null, $param3 = 'default')
  {
    $this->value = $param1;
    self::$staticValue1 = $param2;
    self::myStaticFunction();
  }

  static protected function myStaticFunction()
  {
    // do something
  }
}
```


## CSS

### Naming selectors

* Selector names should describe the content.
* Names are lowercase.
* Use full descriptive words.
* Cascade the name, using a dash (-) as a separator.
* Distinct words in the class name are separated by a dash.