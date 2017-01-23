Some design conventions used in this project (you should try to follow when doing a pull request, ya know, because of consistency):

## PEP-8

Apart from our case conventions, we use PEP-8, because its a reasonable approach to writing readable code and readable code is of course always better...

## Type hinting

We use Python 3.5 style type hinting whereever possible.

[https://blog.jetbrains.com/pycharm/2015/11/python-3-5-type-hinting-in-pycharm-5/](What is type hinting?) 

It is not an absolute must, but contributors should make an effort, because type hinting combined with an IDE
improves workflow so much.

When Python 3.6 is available to the mainstream (as in, there's a stable debian repo for it), we will switch type hinting to the newer Python 3.6 style.

## Case conventions

We prefer the following:
* lowerCaseCamelCase for functions, snake_case for variables.
* UpperCaseCamelCase for classes. 
* CONSTANTS are written in CAPS and SNAKE_CASE.

Makes it easy to distinguish between different kinds of members.

## Standard prefixes 

Some classes have prefixes to indicate:

* AClass - That Class is an **A**bstract class
* IClass - That Class is an **I**nterface

## Member prefixes

We use the standard convention of marking 
* \_protected_stuff by using a leading \_
* \_\_private_stuff by using a leading \_\_

Those prefixes carry the same meaning as in other languages.
We will not accept any code abusing private members "because its python".

