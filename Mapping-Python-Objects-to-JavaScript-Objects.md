Our goal is to map Python objects to JavaScript such that:

* Python objects are represented compactly by the JavaScript engine.
  * e.g. Python classes map to JavaScript hidden classes
* Python objects retain all of the semantics of regular Python objects within the interpreter.
  * Of course, to "native" JavaScript code, the objects *may* look / operate a little funny.
* The objects operate in ECMAScript 3.
  * e.g. they do not use JavaScript getters/setters or other ECMAScript 5/6 features.
  * These features, while powerful, are slower than basic ECMAScript 3 features.

In this proposal, I discuss *new-style* objects, but *old-style* objects can be handled in much the same manner.

## Overview: Python and JavaScript Objects

Let's review how Python and JavaScript objects function.

### Python Objects

* Python objects are, essentially, Python dictionaries with string keys.
  * **Note**: CPython lets you use non-string keys in an object's dictionary, but PyPy *forbids* it.
* Most Python objects are *literally* dictionaries. The `__dict__` property on an object contains a dictionary with all of the properties on the Python object.
  * A property `foo` can be altered on `obj` with `foo.obj = 3` and `foo.__dict__['obj'] = 3`
  * Not all are dictionaries; most builtin types and classes that use `__slots__` lack a `__dict__` property.
* Only string keys in the dictionary are used as object properties.
* Python objects inherit *all* of the properties from their corresponding type objects.
* Python objects support multiple inheritance, but method resolution is [linearized](https://www.python.org/download/releases/2.3/mro/).
  * Attributes are all affixed to the instance object, so it's not possible for an object `foo` to have two values for the attribute `bar`.
  * Constructors must be explicitly chained, otherwise only one is called.

### Comparison with JavaScript Objects

Python objects are *strikingly* similar to JavaScript objects:

* JavaScript objects are, essentially, dictionaries with string keys.
  * Although JS objects have a few reserved properties with special semantics, e.g. `__proto__`.
  * Non-string keys, e.g. numbers, are implicitly converted into string form.
* JavaScript objects use prototype-based inheritance, where objects inherit all of the properties from a *prototype* object. Prototypes can be chained together for arbitrarily long inheritance chains. Like in Python, constructors must be explicitly chained.

## Proposal

I've broken the proposal into several sections below.

### Basic Python Class Representation: Atoms

**Create a JavaScript constructor for each Python class. Prefix Python-visible properties with `$` to avoid collisions with special JS object properties.**

Each Python class will have exactly one JavaScript constructor associated with it that generates a JavaScript object that contains all of the Python *class* properties -- including properties inherited by object instances. We call these objects *atoms*, since they compose together.

Example:

```{typescript}
/**
 * Atom for PyDict.
 */
class PyDictAtom {
  // Note: This is *not* static.
  $__getitem__: new PySyncNativeMethod(function(t: Thread, f: PyFrame, self: PyDict, args: IPyObject[])): IPyObject {
    // etc
  });
}
```

Note that we will *not* use TypeScript inheritance to inherit from Python classes! `Py_Dict` will be mixed into other class' prototype chains. This is a necessity due to Python multiple inheritance (see below).

Due to the way the CPython bytecode works, we know all of the *initial* properties of program-created classes when they are first constructed, allowing us to create atom constructors on-the-fly. Should the properties change post-initialization... see a later section for details.

### Python Class Inheritance

**Use the linearization of the class's type hierarchy as the prototype chain.**

Due to Python supporting multiple inheritance, we need to be able to have multiple versions of a class prototype for different prototype chains. When we encounter a new subclass, we will use the constructor mentioned above to generate a new class *atom* object with the appropriate class properties, and slam it into an appropriate prototype chain.

Thus, given that `PyDict` is a subclass of `Object`, we would construct a `PyDict` object prototype as follows:

```{javascript}
// PyDict inherits from object; temporarily set the prototype of the class constructor function to object.
PyDictAtom.prototype = new PyObjectAtom();

function PyDict() {
  // Constructor for an *instance* of Py_Dict
  // Assign field values here.
}
// Now each instance of PyDict has the prototype chain:
// PyDict -- Object
PyDict.prototype = new PyDictAtom();
``` 

Note that common prototype chains can be recycled, so long as they appear at the end of a subclass's prototype chain.

**The `type` object for a class is merely the class object with `type` on the prototype, and a few special properties.**

Every class in Python has a corresponding `type` object (if it's a new-style class). These `type` objects inherit from `type`, which inherits from `object`.

We can construct this object like so:

```{javascript}
PyTypeAtom.prototype = new PyObjectAtom();
PyDictAtom.prototype = new PyTypeAtom();

function PyDictType() {
  // Special type object property: Tuple that contains the linearization of the inheritance hierarchy.
  this.$__mro__ = new PyTuple();
  this.$__mro__.append(this, Type_Py_Type, Type_Py_Object);
  // Constructor function. Py_Type objects are callable
  this.$__call__ = // etc.
}
PyDictType.prototype = new PyDictAtom();

// We'll keep these type objects around as singletons.
var TypePyDict = new PyDictType();
```

**Note for pedantic readers**: In actuality, the `__mro__` property is a `getset_descriptor` on `Py_Type`, so we would likely not implement it this way. Instead, we would create a private `__mro__` property, and have `$__mro__`, defined on `Py_Type`, return it.

### Bound Methods

To support Python's bound methods, all class methods will be implemented as Python *properties* that return a bound method when accessed through an object. CPython does the same thing.

While this sounds expensive (as binding the method occurs every time a method property is accessed on an object), PyPy's bytecode compiler, which emits CPython 2.7 bytecode, has an option to emit a [new bytecode instruction that removes this overhead](http://pypy.readthedocs.org/en/latest/interpreter-optimizations.html#special-bytecodes). CPython lacks this optimization, and creates a newly bound method each time the property is accessed.

Example:

```{python}
>>>> object.__dict__['__str__']
<function __str__ at 0x0000000101480bc8>
>>>> object.__dict__['__str__'].__get__(object)
<bound method type.__str__ of <type 'object'>>
```

### Special `__dict__` property

By default, Python objects have a `__dict__` property that lets programs access object properties as a Python dictionary. **We can support `__dict__` by making a `Py_Dict` class that encapsulates the JavaScript object corresponding to a Python object and presents it as a dictionary.** For example, `dict.get('foo')` would return `obj_instance['$foo']`, so long as `obj_instance.hasOwnProperty('$foo')` (since `__dict__` does not contain any inherited properties, unless it is a builtin type).

Like generic Python dictionaries, these allow arbitrary keys. However, other implementations, like PyPy, restrict the keys to be *strings only*, which seems like a reasonable restriction.

### Changing Class Properties

Unfortunately, Python programs can *change* and *add* properties to classes post-initialization. This poses a problem, as we have *multiple versions* of the class object in memory: at most one for every subclass.

Thankfully (or weirdly?), Python classes track their subclasses via the `__subclasses__` property. **We can simply apply the change across all unique class objects.** I assume that this is an *uncommon* operation, making the performance tradeoff acceptable.

While CPython does this via a weak reference, we cannot support these via JavaScript. Thus, in Ninia, subclasses will never be garbage collected (since they inherit from `object`, and will thus be in `object.__subclasses__`). We assume that most programs do not dynamically create many class instances.

In addition, to keep the properties on newly constructed atoms for the same class in sync, all atoms will inherit their concrete property values from the first atom object constructed for the class. Thus, if the program adds new properties or modifies existing ones, the new values will be reflected in subsequent atoms. 

### Overriding `mro()`

Python programs can override the special `mro()` method to change the linearization of the inheritance hierarchy, [but only during particular moments](http://stackoverflow.com/questions/20822850/change-python-mro-at-runtime).

**This is a *highly unlikely and uncommon scenario*, but we can actually support it in all modern browsers using `Object.setPrototypeOf()`, or a polyfill of that method, to rearrange the prototypes of all dependent classes during runtime.** JavaScript engines *hate* this function, as it deoptimizes any code that these objects touch, but that's what you get for using so much dynamism.

This approach *can not work* in versions of IE prior to 11, which lacks any way to manipulate the prototype hierarchy. If the `mro()` change does not add additional classes to the inheritance hierarchy, then we can simply, and terribly, mangle every object in each prototype chain to make `Foo`s into `Bar`s in those browsers.

### F.A.Q.

These are questions I tend to ask myself when I'm hacking late at night and my brain's not fully functional. :)

**Why do our object instances inherit from *Atom* objects and not the *Type* object for a class?** For example, `PyString.prototype = new PyStringAtom()`, not `PyStringType`.

In Python, type objects contain fields and methods inherited from the `type` class that are distinct from those inherited by object instances. For example, `object.__mro__` is a function, whereas `object().__mro__` is not.
