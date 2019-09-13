# Acceptance Criteria
In order for any code to be pushed to the master branch, it will have to go through a review process. This review process involves another team member reading all of the code written, inspecting it for code conventions, and testing it to make sure that it addresses the issue it was meant to resolve.

# Code Styles
## Allman Brace style
The allman brace style is noted by the opening brace of any code block starting on the line after it was declared.
This brace style is chosen because it vertically aligns all related curly braces. Here is an example:
```
void foo()
{
   // code goes here
}
```

# Documentation
We will be using Doxygen comments for documentation. It follows the following example:
```
/**
* A description of the method, class, or data type
* @author <name of programmer> required on classes, and methods when appropriate, but not data types
* @param <name of the variable> A description of the variable including its object type. Required for each and every
*                               method parameter for each and every method.
* @return {A description of the return value, including its type.}
*/
```
### Things to note 
* normal block comments start with "/*" while doxygen comments start with "/**"
* Flags start with the @ symbol, above only demonstrates two of the many tags available. See a more exhaustive 