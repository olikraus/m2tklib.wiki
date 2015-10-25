

# Tutorial 1 (dogm128 library): Hello World Example

This tutorial will show:
  * How to display some text on the LCD
  * The three parts in your program to setup m2tklib for the dogm128 library within an Arduino Environment

## Theory

The purpose of the m2tklib is to interact with the user. M2tklib reads button events (see also [Tutorial 2](t02dogm.md)) and
displays something on an output device. This first example will display a small text on the LCD. Three
parts are required:
  * Define the output for the (Graphics-) LCD. This is called an element tree.
  * Assign the root element of this element tree to the library and define the type of the output device
  * Draw the element hierarchy on the output device.

## Example

Reference: HelloWorld example.

The following example is simplified and only includes code, which is related to the m2tklib itself:
```
// ...
#include "M2tk.h"
// ...

M2_LABEL(hello_world_label, NULL, "Hello World");

M2tk m2(&hello_world_label, NULL, NULL, m2_gh_dogm_fbs);

void setup() {
  // ...
}

void loop() {
  // ...
  m2.draw();
  // ...
}
```

In order to work with the library, please include `"M2tk.h"`.  The line
```
M2_LABEL(hello_world_label, NULL, "Hello World");
```
defines an element which is later displayed and shown to the user. `M2_LABEL` is
a simple read-only element. The first argument for `M2_LABEL` defines the name (`hello_world_label`) of the element.
The text (third argument) assigned to `M2_LABEL` will appear on the output device.
Elements could be nested, but in this example, the single element `M2_LABEL` already defindes the complete element tree. So,
the element `hello_world_label` is also the root element and will be assigned to the m2tklib (first argument of the constructor):
```
M2tk m2(&hello_world_label, NULL, NULL, m2_gh_dogm_fbs);
```
As usual within the Arduino Environment, there is a class M2tk, which defines the access to the m2tklib.
In this example `m2` is defined as an object for this class.

**Note:** It is not allowed to define more than one `M2tk` object.

The constructor for `m2` accepts several arguments, two of them are important for this example:
  * First argument: The root element of the element tree.
  * Last argument: The graphics handler (a procedure called `m2_gh_dogm_fbs`) for the output device (dogm128 library)

A graphics handler not only defines the output devices itself. A graphics handler is also responsible how elements are
rendered and displayed on the LCD. The graphics handler sometimes require additional steps. For example the dogm128 handler
also require to know which font to use (see `setup()` procedure in the following example:

```
#include "Dogm.h"
#include "M2tk.h"
#include "m2ghdogm.h"

int a0Pin = 9;
Dogm dogm(a0Pin);

M2_LABEL(hello_world_label, NULL, "Hello World");
M2tk m2(&hello_world_label, NULL, NULL, m2_gh_dogm_fbs);

void setup() {
  m2.setFont(0, font_7x13);
}

void loop() {
  dogm.start();
  do{
    m2.draw();
  } while( dogm.next() );
}
```

Result (EA DOGS102, amber background):

![http://wiki.m2tklib.googlecode.com/hg/pic/dogm128/dogm_helloworld.jpg](http://wiki.m2tklib.googlecode.com/hg/pic/dogm128/dogm_helloworld.jpg)


## Conclusion

  * There can be only one object of class `M2tk`. This means, that only one output device is allowed.
  * The content of the display is build by a hierarchical structure of elements.
  * Any references to elements must use the adress operator `&`.
  * Each output device has a special callback procedure.

# Links

  * Next Tutorial: [Tutorial 2: User Input](t02dogm.md)
  * [Wiki Start Page](m2tklib.md)