# Embedding

Embedding Seal-Ntt with your own program, you can follow these steps:
* [Initialize](#initialize)
* [Parsing](#parsing)
   * [Using The Parser](#using-the-parser)
   * [Error Handling](#error-handling)
* [Functions & Types](#functions--types)
   * [Types](#types)
   * [Functions](#functions)
      * [Register a Function](#register-a-function)
      * [Implement a Function](#implement-a-function)
      * [Using The Results](#using-the-results)
* [Summary](#summary)

# Initialize

To begin using Seal-Ntt in your program, install and build the library, and the `/include` path to your include directory.
After that is done, you can import the header `<seal.ntt.h>` that has the interface to interacting with the Seal Ntt parser.

Before you can start using the parser you need to initialize it, you can do that with: `int SealNtt_Init(int)`.
To free all the memory used by the parser you can use `void SealNtt_Cleanup(void)`

So, the code that uses Seal-Ntt should look this:
```c
void func(void){
   if(SealNtt_Init(SEAL_NTT_MAXFNC) == SEAL_NTT_ERROR) return;
   
   // do stuff....

   SealNtt_Cleanup();
}
```

`SealNtt_Init` returns `SEAL_NTT_ERROR` if it has failed, like many other functions in Seal-Ntt, if it hasn't failed it will return `SEAL_NTT_SUCCESS`,
the macro `SEAL_NTT_MAXFNC` is the maximum amount functions the Seal-Ntt, will be expand upon if the [functions](#functions) section.

# Parsing

## Using The Parser
We parse a file or a string of text as a Seal-Ntt by calling the functions:
`int SealNtt_Load(FILE*,void*,SealNtt_Handler)` for reading from files, or `int SealNtt_Parse(char*,void*,SealNtt_Handler)` for strings.

Where the second argument `void* o` the object to parse into, and the third argument `SealNtt_Handler` is the function that handle writing to that object. For example, if we define a struct named Object, like so:
```c
typedef struct {
   char* name;
   float x;
   float y;
} Object_t;
```
And we would like to parse our properties `x,y,name` from a `.ntt` file that looks like this:
```c
name "Object"
x 5
y 6.4
```
We first need to write an Handler function that takes a `char*` `const SealNtt_Object*` `void*` and gives an int, we'll name it `NttWriteToObject` like so:
```c
int NttWriteToObject(char* property, const SealNtt_Object* value, void* out) {
    Object_t out_t = (Object_t*)out;
    if(strncmp(property, "x", 1) == 0 && value->type == SEAL_NTT_NUM)  {
          // If the property name is 'x' and it has a number, assign it
          return SealNtt_StringToNum(value->data, &out_t->x);
    }
    else if(strncmp(property, "y", 1) == 0 && value->type == SEAL_NTT_NUM) {
          return SealNtt_StringToNum(value->data, &out_t->y);   // We got y
    }else if(strncmp(property, "name", 4) == 0 && value->type == SEAL_NTT_STR) {
          out_t->name = strdup(value->data);                    // value->data gets deleted after the call, so we must copy it.
          return SEAL_NTT_SUCCESS;
    }
    // If the property is not valid return a failure message.
    SealNtt_RaiseError(NTTE_InvalidProperty, property);
    return SEAL_NTT_ERROR;
}
```c
We can see we have 4 cases, the first 3 are assigning the Seal-Ntt properties to our output object, and the final one is a failure case.
Noice in our x & y cases that even though we know we got a number, we cant assign to to x right away, that is because `SEAL_NTT_NUM` we have a string
that can be a number, more specifically a string that starts with a digit. This is necessary so we could easily read float, int and hex formatted numbers. It can be done simply by calling `SealNtt_StringToNum(char* str, float* num)` and passing the string we want to turn to a number will write the result into our pointer, and if we get an invalid string, Seal-Ntt will automatically throw an error and return `SEAL_NTT_ERROR`. We need the value to only be an int (or in hex format) we can call `SealNtt_StringToInt(char* str, int* n)`, this function will also fail if get a float.

In the case for the name property we need to duplicate the value of value->data because its a temporary value that will get freed when the handler is done, so make sure to not store any references from any `SealNtt_Object` types.

In the final case, we didn't get a valid so we throw an error with `SealNtt_RaiseError` and return `SEAL_NTT_ERROR` to the the parser an error happend while calling this function.

Now in our main function we can write:
```c
Object_t o = {NULL, 0, 0};
if(SealNtt_Parse("x 5\ny 6.4\nname \"Object\"", &o, &NttWriteToObject) == SEAL_NTT_ERROR) {
     // Handle error
}
```      
If you have a FILE* you can call `SealNtt_Load` to parse your file.

## Error handling

When a `SEAL_NTT_ERROR` is returned we usually also call `SealNtt_RaiseError` to get the formatted thrown error you can call `char*  SealNtt_VerboseError(void)` That will return a string containing the error.
If you would to get the unformatted version of an error you can call `char* SealNtt_VerboseErrorCode(SealNtt_Error)`.
After an error is handled, call `void SealNtt_CleanError(void)` to dispose of the error.

# Functions & Types

## Types

In the previous section, we noticed that we can only use 2 types, `SEAL_NTT_NUM` and `SEAL_NTT_STR`, which is a bit underwhelming. Luckily we can add and register new types with SealNtt. Notice that a type is basically an integer, which you can use to identify the value inside a `SealNtt_Object`.

The sytnax to add new a type is pretty straight forwards
```c
int type = SealNtt_NewType();
``` 
This will give you a new number, that should be associated with a new type and is unique. I recommend storing those values as global variables so the can be used in your handlers and functions.
Notice that calling `SealNtt_Cleanup` you should recall `SealNtt_NewType` to reregister all types.

## Functions

Our types don't seem that useful when we realize that the parser can only detect strings and ints. To actually get use out of your types we need to define & implement function that the parser can call to generate `SealNtt_Object` with our custom types.

### Register a function
Before we get to implementing a function we need to define it, lets say we want to create a function named `point` that gets 2 numbers and return a new type will call `PointType`, inside the .ntt file it will like this:
```c
point [x] [y]
```
In C c our function will be named `Ntt_MakePoint`.
To register it we can wall `SealNtt_NewFunction("point", &Ntt_MakePoint, 2)`, The first argument is the name of our function inside the ntt file,
The second one is a pointer to the implementation of our function (will get to it later) and final one is the expect argument count, call the function with less arguments will raise an error. If we defined more functions then the parser can remember, an error will be raised. To allow for functions change the value given when calling `SealNtt_Init` (SEAL_NTT_MAXFNC = 10) to a larger number, also if you need to save memory you can give it a lower number or give it 0 to disable the functions feature.

### Implement a function

Our function header should like this:
```c
int Ntt_MakePoint(SealNtt_Object* out, SealNtt_Object* argv, size_t argc);
```
The first argument is a pointer to an output `SealNtt_Object`, `argv` is an array of `SealNtt_Object` that has `argc` elements, `argc` will always be the same value that we define while registering the function.
We know that we want to return a `PointType` from the function, as discussed before.
In C we can treat our `PointType` as an array of 2 floats. so we can start with these 2 lines
```c
out->type = PointType;
float* p = out->data = malloc(sizeof(float) * 2);
```
Remember we defined that the `point` function will get 2 numbers, so we also need to verify that that happens, so before the 2 line we can add:
```c
if(argv[0].type != SEAL_NTT_NUM || argv[1].type != SEAL_NTT_NUM) {
   SealNtt_RaiseError(NTTE_InvalidArgument, SEAL_NTT_FUNCTION);
   return SEAL_NTT_ERROR;
}
``` 
`SEAL_NTT_FUNCTION` is name of the function that is currently called.
Now that we verified we have 2 numbers as inputs we can write to our array, like so:
```c
if(SealNtt_StringToNum(argv[0].data, &p[0]) == SEAL_NTT_ERROR) return SEAL_NTT_ERROR;
SEAL_NTT_SAFE(SealNtt_StringToNum(argv[1].data, &p[1]));

return SEAL_NTT_SUCCESS;
``` 
Notice that even we verified we have 2 numbers we didn't verify that we can translate them, so we need to wrap our translation call with an if statement, or we can use the macro `SEAL_NTT_SAFE` to exit out of the function if the call inside failed.

So our final function should look like:
```c
int Ntt_MakePoint(SealNtt_Object* out, SealNtt_Object* argv, size_t argc) {
   if(argv[0].type != SEAL_NTT_NUM || argv[1].type != SEAL_NTT_NUM) {
      SealNtt_RaiseError(NTTE_InvalidArgument, SEAL_NTT_FUNCTION);
      return SEAL_NTT_ERROR;
   }
   out->type = PointType;
   float* p = out->data = malloc(sizeof(float) * 2);

   if(SealNtt_StringToNum(argv[0].data, &p[0]) == SEAL_NTT_ERROR) return SEAL_NTT_ERROR;
   SEAL_NTT_SAFE(SealNtt_StringToNum(argv[1].data, &p[1]));

   return SEAL_NTT_SUCCESS;
}
```
### Using The Results

Now we have a way to create `point` types inside the .ntt file we handle them in our handler function.
If we add another case like:
```c
...
if(strncmp(property, "xy", 2) == 0 && value->type == PointType) {
   out_t->x = ((float*)value->data)[0];
   out_t->y = ((float*)value->data)[1];
   return SEAL_NTT_SUCCESS;
}
...
```
Now in our .ntt file instead of writing
```c
x 5
y 6.5
```
We can write
```c
xy point 5 6.5
```
And achive the same result.

# Summary

And that's all to embed the language in your own code, you can easily create readable templates and quickly parse them onto your structures.