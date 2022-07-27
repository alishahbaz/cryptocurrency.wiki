
* `Bitcoin` inside it uses cryptography.

* The most famous primitive/characteristic of cryptography is encryption but you will be surprised to know bitcoin doesn't use encryption.

Cryptography:  `two types of primitives `
> `Confidentiality` - (Used to make sure data is kept secret that is supposed to be Kept SECRET by using Encryption)
  There are two types of Encryption  
  1. Public key Encryption 
  2. Symmetric Key Encryption

> `Integrity` - (Used to make sure data is not modified/Provides assurances that data has not been modified)
  One example let's say Alice is transmitting a message to Bob, Bob receives the message Bob wants to know that this message is exactly the 
  same as when Alice sent it. Alice's computer didn't change it or maybe it's going across the internet so there's a bunch of routers or 
  different middleboxes that touch this data they have the potential to change the data and so Bob wants to know that this data was 
  unmodified.
  In particular, it's not going to prevent the data from being modified but it will be able to detect it. so when it sees the data and it 
  hasn't been modified it be able to know it and if it has been modified it will be able to detect that data has been modified.
  To make all of that work we have a bunch of integrity primitives there are `three major ones and two of them are the ones that are used by
  `Bitcoin` 
   1. Hash function  - used extensively by bitcoin
   2. Digital Signature  - used by bitcoin
   3. MAC - doesn't use mac


### 1. Hash Function
    It's an algorithm, it takes one input/data and produces an output called a fingerprint.
    a fingerprint is a unique identifier/string.
    y = H(x)
        output = y
        hash = Hash function
        input = x , pre-image

The hash function is not secret, it's a publically defined algorithm.
   - MD4 / MD5 -- not secure anymore  
   - SHA1 - is not secure anymore, flaws were found recently.
   - SHA2 - Secure > SHA256(bitcoin uses it) , SHA512
   - SHA3 - Newly standardized 
   - RipeMD - 160 Bitcoin

The hash function is deterministic
   -  Same input will result in the same output.
   -  Input of the hash function can be of any size
   -  Large data can have a smaller and unique output when passed through HASH.
   -  SHA256 - 256 represents output size. 256 bits output. vice versa.

Linux Application
   -  shasum -a 256 'filename' 
   -  hash output is represented in HEX
   -  function only hash the content of the file, not the name of the file.

Properties
   - Pre-Image resistance (given a d-bit output, its infeasible to find any input)
   - Infeasible =!= impossible (too hard for a modern computer to compute the input) - a big number of possibilities to search.
   - 30-bit message   = 2 power 30 = 1 second 
   - 60-bit message   = 2 power 60 = 10 minute with big network of cluster computers
   - 112-bit message NIST recommended = 2 power 112 = impossible/ infeasible for all computers for millions of years.
   - NIST is a US body.
   - Quantum computer doesn't offer much in terms of exhaustive search.
   
Pre-Image Resistance
   - The hash function is one-way.
     If you have input, you can get output but you can't get input if you have output. there is a possibility there will be more than one 
     input that will produce the same output. when this happens it is called a collision
   - for sha256, without a significant break this takes 2 power 256 messages. the number is a lot more than NIST 112.

Collision Resistance
  -  it should be hard to find the collision 


### 1. Digital Signatures




