# VASM Instruction Set Summary

## 1. Introduction

VASM stands for Virtual ASM and it's a agnostic “machine code” instructions.
Like mentioned in [this link](http://hhvm.com/blog/6323/the-journey-of-a-thousand-bytecodes)

> While a lot of assemblers might be concerned about moving values into 
appropriate  registers  and issuing type/size-specific cpu instructions, 
this form stops slightly  short and focuses on the job at hand with arguments 
and addresses being relegated to “virtual” registers and instructions. 

For example, Vasm code to test the result value of a previous expression, 
and jump on a non-zero value might look like the following:

`v << cmp{ inst->src(0), 0 };

 v << jcc{ CC_E, {inst->next()} };`
    
We don’t need to care, at this point, what register inst->src(0) refers to 
(e.g. rax, ebx, ch, dl, rdi, esi, etc…), only that it is the same register 
which came from some prior instruction’s ->dest() (destination). Similarly, 
we’re not concerned with how equality is checked. On x86 this might be done 
by testing the Zero flag, on others it may be by checking the negation of a 
“Difference” flag.  Lastly, we don’t need to know where the next instruction’s 
entry point is at. It could be one byte ahead (meaning no jump need be 
performed at all), 64 bytes on (calling for a short jump), or at the other 
end of our memory model entirely (necessitating a long jump). The next, and 
final step of compilation will take care of all of these details for us.