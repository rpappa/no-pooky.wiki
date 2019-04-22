Using acorn-loose we parse the pooky.js file as an [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree). Take a look at https://github.com/estree/estree

Now we have two goals:
1. Find the AES function
2. Find the AES key

# Finding the AES function

We walk the AST and visit each function declaration, on each function declaration, we visit each switch statement (those familiar with pooky understand that jscrambler uses switch statments for control flow flattening). On each switch statement we look for assignments of large arrays used for AES encryption to identify the function as an AES function. There are actually two AES functions in pooky, one for encryption and one for decryption, so we count how many times each is called in the code and assume the one that occurs more is the one used for encryption.

# Extracting the AES key

After we've found the AES function, we walk it and visit each assigment expression with the `^=` operator. There's only a few of them but to narrow it down to find references to the key expansion array, we look for a 2d array by finding expressions of the format arr[r][c] as opposed to just arr[i]. It turns out that there's only one time a 2d array is referenced in a bitwise or assignment, so we assume its the key expansion array.

The actual conversion to an AES key happens in `dynreverse-oo.js`

# Failure points

* If pooky goes back to using `eval` to execute the bulk of its logic parsing the main file statically won't work. One possible fix is to hook `eval` and parse every time new code is added via it.
* If the decryption function is called more than the encryption it will possibly fail, if the key expansion array in decryption is different than the one in encryption. 
* They could change the way they reference the key expansion array, for example by getting a reference to the row `let row = arr[r]` and then assigning by `^= row[c]`
* Probably more too, will probably have to get creative down the line