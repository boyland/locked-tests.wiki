## Overview
## Using
## Implementing

To implement random testing, one should extend the class
`AbstractRandomTest` parameterized by the (main) reference
implementation class (REF), and the (main) class being tested, called the
Situation Under Test (SUT). 
The new class must call
the super constructor
with a number of parameters (explained below).  The concrete class
must also implement `randomCommand` taking a Java library
`Random` instance and returning a `Command` instance.

### Values

The values involved in testing: object instances passed as parameters,
used as method receivers and returned in results are divided into two
classes: objects and (pure) values.  Pure values must be treated the
same by the REF an SUT classes, must provide an `equals`
method, and be convertible to string form and back.  Pure values need
not be actually immutable in Java, only immutable during random testing.

Object types are presumed mutable with object identity, and must be
declared by calling 
`registerMutableClass` with the class for the reference
implementation, the class for the SUT implementation (which is often
the same as the class for the reference implementation), the way the type
should be printed in a test and what (unique) prefix should be used
for names of instances.  This is done automatically for the REF and
SUT classes by the `AbstractRandomTest` constructor.  A common
secondary mutable class is an iterator.  As instances of object
classes are created, they are remembered in a table which associates
the REF instances with the corresponding SUT instances.

Only object values can be the receivers of method calls tested.

### Lifting

When we execute commands, we need to distinguish a normal termination
from an exceptional termination.  Thus the commands will typically
take functional values that return a `Result<`T`>` for some T.  We
distinguish `ExceptionResult` from `NormalResult` (for pure values) and
from `ObjectResult` (for object values).  There is a further result
type `ChoiceResult`  to handle nondeterminism.  A void result is
handled by a void normal result.

`AbstractRandomTest` provides a method `lift` (actually several
overridings thereof) to convert a functional value to a lifted
functional value.  It catches any exception and returns an exception
result, otherwise the appropriate value result (normal versus object,
depending on additional arguments---an object result requires the
registration information).

### Commands

The command interface for random testing provides methods that enable
a command to be run and also to be printed.  A command encapsulates a
method call or a constructor call.  It has the following
methods:
* `execute(`asReference`)`
 This method executes the command, either using the reference
 implementation or the SUT implementation, depending on the boolean
 parameter.
* `code(`lb`)`
  This method returns a string for the command using the literal
  builder parameter.  A literal builder is a class with a
  `toString` method that accepts a value and returns a string
  representation for that object.  `AbstractRandomTest` is a literal
  builder itself and handle converting all object values, strings,
  characters and various 
  number classes to Java code.  The concrete class extending
  `AbstractRandomTest` will need to override `toString` to support any
  additional pure value classes.

There are a number of predefined classes implementing this interface,
each handling different configurations of arguments: whether pure
values or object values.  Object values are handled by passing in the
mutable class registration as well as the index of the specific value
in the table of instances.  Pure values are handled by passing in the
value.  The constructors of `Command` classes also
take functional values representing the method or constructor being
called, as well as a string to be used to generate the code.  By
default, this string is taken as the name of the method, the receiver
is placed before with a separator dot and the
arguments are separated by commas and placed in parentheses after.
However, one may also use a template with dollar sign (`$`)
followed by a zero-based (single digit) index used to refer to a
particular argument.  If the system detects a dollar sign in the
string, the template is used with all the arguments.

### Constructor parameters

The `AbstractRandomTest` class constructor has a number of parameters:
* `rClass`
  The reference class
* `sClass`
  The SUT class, class being tested
* `typename`
  The string to used to declare something of the SUT type.
* `prefix`
  The prefix to use for local variables of the SUT class.
* `total`
  The maximum number of tests to generate for each size.
* `testSize`
   The maximum length of a test to generate.
   We start with a limit of ten tests before clearing everything and
   starting over with no objects.  After `total` tests have been
   generated and tested 
   successfully, we double the test size and start over generating
   `total` tests.
   Initially ten, and then
   doubled after executing `total` tests.  This repeats until the
   `testSize` bound is exceeded, at which point the system declares
   that the SUT has passed random testing.
* `assertsRequired`
   whether to fail immediately with a message if assertions are not
   enabled.  (Default: `true`)

### randomCommand

### Optional overrides

#### printHelperMethods

#### printImports

#### toString

<!---
LocalWords:  AbstractRandomTest SUT randomCommand ExceptionResult
LocalWords:  registerMutableClass NormalResult ObjectResult toString
LocalWords:  ChoiceResult asReference rClass sClass typename testSize
LocalWords:  assertsRequired printHelperMethods printImports
-->
