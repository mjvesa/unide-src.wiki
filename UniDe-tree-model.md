The core of UniDe is the model. The model is represented as program for a stack-based virtual machine. The virtual machine contains four instructions, which is sufficient to express tree structures that could be done with HTML. The instructions are as follows:

* ( creates a new subtree
* ) ends a subtree
* = sets an attribute or property
* any other values are pushed onto the stack

An example design is like this:

    div
    (
        style
        background-color: red
        =
        id
        my-div
        =
        span 
        (
            textContent
            this is a span
            =
        )
    )

In this format each instruction is on its own line. Obtaining an array of instructions from a piece of program text is achieved by using split() and additionally trim() to get rid of whitespace.

When executing this code, first “div” is pushed onto stack. Then “(“ creates a new element. It pops “div” off the stack and uses it as the parameter to createElement. Next “style” is pushed onto stack and then “background-color: red”. “=” pops them of the stack and sets the attribute “style” to the value “background-color: red”. After that “id” is read, then “my-div”. “=” is encountered and the id attribute of the element is set to “my-div”. Next “span” is pushed onto stack and “(“ creates a new span element. After that, “textContent” is pushed and “this is a span” after that. Now, when “=” is encountered, the value is a property of the span element. It is then set as a property instead of using setAttribute on the element. Finally, “)” is interpreted and we step the the parent element. The final “)” causes another step to the parent. The initial element now contains a complete DOM subtree and can be appended to the UI.

The EBNF definition of the syntax of the language is as follows:
```
Component ::= tagname '(' {Attribute} {Component} ')'
Attribute ::= attributename attributevalue '='
```

There are a few properties of this language that make it a great choice for the model:

* The code is linear, so to mark a place in the tree one only needs to make note of it’s index in the array of instructions. This simplifies DnD operations.
* Transforming the model into different formats is can be done by writing an interpreter. The interpreters are short and generic enough that new interpreters can be created using a factory function to which we provide code for handling the three different instructions. Pushing new values onto the stack is a shared instruction.
* The outline and paper are both produced from the model using interpreters that are highly similar. This similarity  makes it possible to perform DnD between paper and outline out of the box.
* The attributes are not just element attributes, but also properties can be specified. This allows using textContent for inserting text nodes into elements, simplifying the model further. It will also allow setting placeholder content simply by entering them into the properties.
