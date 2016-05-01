Welcome to the WorkingMonads wiki!


Continuation Monad Cont[R,A] is a wrapper around (A=>R)=>R, i.e. maps the space of functions A=>R into R.

Given fixed a:A, the simplest continuation maps all functions to that point (f:A=>R)=>a.

Single point evaluation: unit(a: A) is defined as f=>f(a)

Given m: Cont[R,A], m.map[B](k: A=>B): Cont[R,B], 

 