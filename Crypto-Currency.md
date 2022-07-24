
* `Bitcoin` inside it uses cryptography.
* The most famous primitive/characteristic of cryptography is encryption but you will be surprised to know bitcoin doesn't use encryption.

Cryptography: has two types of primitives 
> Confidentiality - (Used to make sure data is kept secret that is supposed to be Kept SECRET by using Encryption)
  There are two types of Encryption  
  1. Public key Encryption 
  2. Symmetric Key Encryption

> Integrity - (Used to make sure data is not modified/Provides assurances that data has not been modified)
    
    One example let's say Alice is transmitting a message to Bob, Bob receives the message Bob wants to know that this message is exactly the 
    same as when Alice sent it.
    Alice's computer didn't change it or maybe it's going across the internet so there's a bunch of routers or different middleboxes that 
    touch this data they have the potential to change the data and so Bob wants to know that this data was unmodified
    
    In particular, it's not going to prevent the data from being modified but it will he'll be able to detect it.
    so when he sees the data and it hasn't been modified he'll be able to know it and if it has been modified he will be able to detect that 
    it's been modified.
    To make all of that work we have a bunch of integrity primitives there are three major ones and two of them are the ones that are used by 
    Bitcoin is so a building block it's not really integrity primitive in and of itself it's more of a building block but it's called a 
    hash function which is something that Bitcoin makes extensive use of the others what's called a digital signature so we're going to talk 
    in detail about what these two primitives are and what exactly they're doing for you and there's also something just for your interest 
    called a Mac it's kind of like a digital signature where the keys are arranged in a slightly different way
   
  1. Hash function 
  2. Digital Signature 
  3. MAC


