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
     - Setter
     - Getter
     - Utility
     - to_string() specific method we use to debug the code
     - operator overload
     - other methods
  - protected:
     - Attributes
     - Constructor
     - Utility (if any because utility should be public)
     - operator overload
     - other methods
  - private:
     - Attributes
     - Constructor
     - Utility (if any because utility should be public)
     - operator overload
     - other methods