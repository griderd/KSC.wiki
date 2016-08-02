KSC is a C language subset that translates into KerboScript to run on a kOS machine natively.

# Syntax
KSC follows standard C syntax. The following is an example of a "Hello World" program:


```C
/* helloworld.c */
/* An #include <stdio.c> is not necessary here because C 
   will interact with kOS built-in functions without includes. */

int main(void)
{
    print("Hello World!");
    return 0;
}
```

This will generate:
```
@lazyglobal off.

main().

function main
{
    print "Hello World!".
    return 0.
}
```