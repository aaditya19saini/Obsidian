Every **int** is of the same size; that is, the compiler sets aside the same fixed amount of memory

for each **int**. On a typical computer or phone, that amount is 4 bytes (32 bits). Similarly, **bools**,

**chars**, and **doubles** are fixed size. You’ll typically find that a computer uses a byte (8 bits) for a **bool**

or a **char** and 8 bytes for a **double**. Note that different types of objects take up different amounts of

space. In particular, a **char** takes up less space than an **int**, and **string** differs from **double**, **int**, and

**char** in that different strings can take up different amounts of space.

1. string doesnt have a set amount of memory for it
2. Promotion of one data type into teh other 
3. narrowing, we mean that a value is turned into a value of another type that does not equal the original value.
4. TRUNCATE-CHANGES from double to int-narrows 
5. floating point values
6. ![[Pasted image 20261226225633.png]]
7. Computation 