## Welcome to the php-validator wiki!

### Support validations:

`image`  
`mimes`  
`required`  
`email`  
`integer`  
`array`  
`confirmed`  
`min`  
`max`  
`string`  
`number`  
`nullable`  
`required_with_all`  
`strong_password`  

***

**This library provides an efficient way to validate form inputs just like in Laravel.**

### How to use?
1. Install via composer `composer require crazymeeks/php-validator dev-master`  
2. After downloading, use `Crazymeeks\Validation\Validator` class anywhere in your code:  
`composer require crazymeeks/php-validator dev-master`

### Example
```php
<?php

namespace YourNamespace;

use Crazymeeks\Validation\Validator;

class SampleClass
{
     /**
      * @var \Crazymeeks\Validation\Validator
      */
     protected $validator;

     public function __construct()
     {
           $this->validator = new Validator;
     }
     public function formAction()
     {
           if ( isset($_POST['submit']) ) {
               // Validate data
               $this->validator->make($_POST, [
                     'firstname'  => 'required|min:10|max:30',
                     'email'      => 'required|email',
               ]);

               // check
               if ( $this->validator->fails() ) {
                     echo "Opps!, missing required field.";
               }
           }
     }
}
```
**Array fields validation**  
If you have an array of form inputs like `<input type="text" name="email[]">`, you can validate this by just passing the `input name` followed by dot(.*) asterisk notation.  
```php
<?php
$this->validator->make($_POST, [
    'email.*'   => 'required|email'
]);
```

This works also on mime types like images, pdf files, etc.  

**Image & Mime type validation**  
```php
<?php
// Mime
$this->validator->make($_POST, [
    'file'  => 'mimes:jpg, png, bmp'
]);

Image
$this->validator->make($_POST, [
    'file'  => 'image'
]);