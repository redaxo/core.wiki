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