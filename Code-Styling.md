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

class myclass
{
  private $value;

  public function myfunction($param1, $param2 = null, $param3 = 'default')
  {
    $this->value = $param2;
    if($param1)
    {
      doSomething();
    }
    else
    {
      doSomethingOther();
    }
  }
}
 
```


## CSS

### Naming selectors

* Selector names should describe the content.
* Names are lowercase.
* Use full descriptive words.
* Cascade the name, using a dash (-) as a separator.
* Distinct words in the class name are separated by a dash. It's clear, readable and gives the underscore a well-deserved break.
* Use names that describe the content, rather than the presentation