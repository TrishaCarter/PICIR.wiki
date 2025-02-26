This GitHub consists of two Python files, where "test.py" is a test case being used throughout our C -> IR -> C compilation/decompilation process. The second is "decompiler.py" that parses tokens from the input function in order to translate to C code. 

End of C -> IR -> C pipeline; can see full process here: https://github.com/dubya62/optimizinator69420.

Object-oriented around the language being converted to from IR so that multiple languages could be added in the future. 

# IRToCDecomplier Class

# Generating C code
  - Takes in an IR Function object containing:
     * mapping of variable to respective types ex. "#1":"i32", 
     * required libraries ex. ["include <stdio.h>"], and 
     * any external libraries required ex. {"#3":"printf"}

# Handling tokens
  - iterates through token list to call necessary functions dependent on token

# Handling if-else blocks
  - When iteration reaches "if" this function handles the conversion of the series of tokens until "else" is reached

# Handling operations
  - Handles all simple arithmetic operations including:
      modulus,
      xor,
      bitwise and,
      bitwise or,
      subtraction,
      addition,
      less than,
      greater than,
      multiplication,
      division,
      right shift,
      left shift,
      set equal to
  - Handles more complex operators like access (list access), ref & deref (pointers), call, and labels

# Handling variables
  - Given primitive types, convert to C variable types