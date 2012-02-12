## PHP

* Two spaces for indentation, no tabs
* Unix line delimiters (LF)
* UTF-8 without BOM
* Remove trailing whitespace (if the editor supports this)
* Empty line at end of file
* Generally single quotes
* No php-closing (?>) tag at end of file 

```php
<?php

class rex_my_class
{
  private $value;

  protected
    $value1 = array(),
    $value2,
    $value3 = '';

  static private
    $staticValue1,
    $staticValue2;

  public function myFunction($param1, $param2 = null, $param3 = 'default')
  {
    $this->value = $param2;
    self::$staticValue1 = 'abc'. $param2 .'def';
    self::myStaticFunction();

    if($param1)
    {
      doSomething($param1, $param3);
    }
    else
    {
      doSomethingOther();
    }
    $var = $param1 == null ? 'value1' : 'value2';

    $count = getCount();
    for($i = 0; $i < $count; ++$i)
    {
      // do something
    }
    foreach($this->value1 as $key => $value)
    {
      // do something
    }

    switch($param3)
    {
      case 1: doSomething1(); break;
      case 2: doSomething2(); break;
      default: doSomethingDefault();
    }
    switch($param3)
    {
      case 1: 
        doSomething11(); 
        doSomething12(); 
        break;
      case 2: 
      case 3:
        doSomething2(); 
        break;
      default: 
        doSomethingDefault();
    }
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