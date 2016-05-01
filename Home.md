Welcome to the WorkingMonads wiki!


Continuation Monad Cont[R,A] is a wrapper around (A=>R)=>R, i.e. maps the space of functions A=>R into R.

There are two special cases of Cont monads. 
Given fixed a:A, the simplest continuation maps all functions to that point (f:A=>R)=>a;
the other choice we can map f:A=>R to f(a), we denote this monad as unit(a)

Given k:A=>B we want to map functions B=>R to A=>R
F: (B=>R) => (A=>R), let f:B=>R, and a:A => f(k(a)), so F(f) = f compose k

 

 