## Welcome to the php-validator wiki!

### Supported validations:

`image`  
`mimes`  
`required`  
`email`  
`integer`  
`array`  
`confirmed`  
`min:value`  
`max:value`  
`string`  
`number`  
`nullable`  
`required_with_all:input1,input2,...`  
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

**image & mimes:jpeg,jpg,... type validation**  
```php
<?php
// Mime
$this->validator->make($_POST, [
    'file'  => 'mimes:jpg, png, bmp'
]);

// Image
$this->validator->make($_POST, [
    'file'  => 'image'
]);
```
**confirmed validation**  
This validation is useful if have input that needs to be confirmed. For example, if the field under validation is `password`, a `password_confirmation` must also exist in your input data.  
```php
<?php
$this->validator->make($_POST, [
     'password'    =>  'confirmed'
]);
```

**required_with_all:foo,bar,... validation**  
The `required_with_all` validation works pretty much the same with Laravel's `required_with_all`. In Laravel documentation, it states: The field under validation must be present and not empty only if all of the other specified fields are present.  

In our example below, the `field1` and `field2` will be required if and on if the `checkbox1` and `checkbox2` are checked.
```php
<?php
$_POST = [
    'field1' => '2018-10-09',
    'field2' => '2021-10-09',
    'checkbox1' => 'on',
    'checkbox2' => 'on',
];

		
$this->validator->make($_POST, [
    'field1' => 'required_with_all:checkbox1,checkbox2',
    'field2' => 'required_with_all:checkbox1,checkbox2',
]);
```
**strong_password validation**  
In order to pass the validation under strong_password, your input must satisfy the following:  

Password must contain atleast:
```
1. one(1) uppercase
2. one(1) lowercase
3. one(1) number
4. one(1) special character
5. and at least 8 characters
```
```php
<?php
$_POST = [
   'password' => '8l(F8394850'
];


$this->validator->make($_POST, [
    'password' => 'strong_password',
]);
```
### Error messages
You can get the list of errors by calling the `getMessage()` method of the validator instance right after you call the `fail()` method.  
```php
<?php
$this->validator->make($_POST, [
   'firstname'  => 'required|min:10|max:30',
   'email'      => 'required|email',
]);

// check
if ( $this->validator->fails() ) {
    echo "Opps!, missing required field.";

    // print error messages from validator
    $errors = $this->validator->getMessage();
    print_r($errors);
}
```
