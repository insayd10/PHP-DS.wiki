# PHP-DS is very simple. You can learn it completely in 16 steps :)

***

## Let's look at the contents of our files:
***
### example-lang/EN.php :
```php
<?php
$dil= 
[
"class_name"				=>		"example",
"F1"						=>		"introduce_yourself",
"F2"						=>		"say_hello",
"$1"						=>		"presentation"
];
```
***
### example.php :
```php
<?php
#CALL PHP_DS CLASS
$PHP_DS_LANGUAGE="EN";
include("../PHP-DS/PHP_DS.php");
#CREATE AN OBJECT FOR PHP_DS
$x = new PHP_DS_SUPPORTED("example-lang/EN.PHP");


//----------------------------------------------------------------------------------------------------
// Let's do our settings
//----------------------------------------------------------------------------------------------------
#Change Class Name
$x->class ="class_name";
#Key Type
$x->using="object";
#Function default indicator
$x->functions_d="A_Function";
#Variable default indicator
$x->variables_d="A_Variable";
//----------------------------------------------------------------------------------------------------
// Let's start creating our code :)
//----------------------------------------------------------------------------------------------------
$x->code='  
class class_name
{
public $A_Variable1="its null";
public function A_Function1()
{
  echo $this->A_Variable1;
}
public function A_Function2()
{
  echo "Hello<br>";
}
}
';

//----------------------------------------------------------------------------------------------------
// And use our code
//----------------------------------------------------------------------------------------------------
$x->add();
$y = new example;
$y->presentation="I'm PHP-DS. I am a language pack for PHP classes.";
$y->say_hello();
$y->introduce_yourself();
```
***
1. We chose to use PHP-DS language: ``$PHP_DS_LANGUAGE="EN";``
2. We included PHP_DS: ``include("../PHP-DS/PHP_DS.php");``
3. We created an object to use PHP_DS:`` $x = new PHP_DS_SUPPORTED("example-lang/EN.PHP");``
4. We have described how we define our class name in our language file:`` $x->class ="class_name";``
5. We mentioned that our class can be used as an object:`` $x->using="object";``
> or or static: ``$x->using="static";``
6. We have set out how to rank our functions(A_Function1,A_Function2): ``$x->functions_d="A_Function"; ``
7. We have set out how to rank our variables(A_Variable1,A_Variable2):`` $x->variables_d="A_Variable";``
8. We started coding our class: ``$x->code='codes with out "<?php" tags';``
9. "class class_name {" we created a class with our original class name above.
10. We created a function with the function sequence we defined. : 
``
public function A_Function1()
{
  echo $this->A_Variable1;
}``
11. We created a function with the function sequence we defined: ``public $A_Variable1="its null";``
12. We started the PHP-DS Language Support : ``$x->add();``
13. We used our class with language support: ``$y = new example;`` --> we have specified the sample language in the language file.
14. We assigned a value to the variable in the language file: ``$y->presentation="I'm PHP-DS. I am a language pack for PHP classes.";``
15. We run the function we gave the name in the language file: ``$y->say_hello();``
16. We run the function we gave the name in the language file: ``introduce_yourself();``
