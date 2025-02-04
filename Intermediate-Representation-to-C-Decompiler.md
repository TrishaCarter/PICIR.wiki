This GitHub consists of two Python files, where "test.py" is a test case being used throughout our C -> IR -> C compilation/decompilation process. The second is "decompiler.py" that parses tokens from the input function in order to translate to C code. 

End of C -> IR -> C pipeline; can see full process here: https://github.com/dubya62/optimizinator69420.

# Generating C code
  - Places items that do not need handling
      - ex. Importing libraries
  - structures C function with name, arguments, and brackets
  - appends results of token handling function with proper indentation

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
  - Handles more complex operators like access (list access), ref & Derek (pointers), call, and labels

# Handling variables
  - Given primitive types, convert to C variable types