# Rough convention

Too lazy to define it ATM. will update later. But:

- Filename should use snake case
- Class name use camel case
- private/protected attribute always begin with "m_" (m_gameObjects) (I know it should be something else, but it's a bit to late to refactor everything at the moment)
- your variable MUST be easily understandable
- do standard C header + files for each class
- you have to define public, then protected, then private attributes/methods 
- define all attribute first then define the methods
- try to group the submodule correctly (input will only contain things related to input), if not I'll be refactoring it later
- in each codes the order of the code must be
  - public:
     - Attributes
     - Constructor
     - Setter (inline) method name should always begin with set. exception is allowed if the setter require more than a single line.
     - Getter (inline) method name should always begin with get exception is allowed if the getter require more than a single line.
     - Utility (depends, but if possible inline) method that begin with is, always defined here
     - operator overload (inline)
     - to_string() specific method we use to debug the code
     - main methods (the main methods this class is created for)
     - override methods (for methods that is overriding)
     - other methods (other helper methods such as to_vec2() which is nice to have, but not neccessary main function)
  - protected:
     - Attributes
     - Utility (if any because utility should be public)
     - main methods (the main methods this class is created for)
     - override methods (for methods that is overriding)
     - other methods (other helper methods such as to_vec2() which is nice to have, but not neccessary main function)
  - private:
     - Attributes
     - Utility (if any because utility should be public)
     - main methods (the main methods this class is created for)
     - override methods (for methods that is overriding)
     - other methods (other helper methods such as to_vec2() which is nice to have, but not neccessary main function)