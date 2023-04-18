# Issues Solving

## Main goal / general task for Bochs.Net

This is a C# version of the famous Bochs IA-32 (x86) PC emulator written in C++. We trying to rewrite the original C++ code using C# in a readable intuitive way. This is the only managed C# emulator for x86 CPUs. The main goal/task is to do this old new thing. :)

For creating new Issues please use ["Issues"](https://github.com/mediaexplorer74/BochsNet/issues) page.

## RETnear16 Issue

CPU executes wrong instructions after return.
it executes the next instruction in Pool after Ret.

CommitTrace is updated to :

public void CommitTrace(uint InstructionLength)
{
  mPIndex = mPIndex_Start+ InstructionLength;
}


the issue was in mPIndex points wrongly after the pool so the execution loop is not ended after Ret and tries to get the next -non existed instruction - from pool.


Resolved


## Instruction Address Displayed Wrongly

Instruction address points to the next instruction instead of the current executed one.

Resolved


## Call Instruction

Implementing call instruction.

I will implement the minimum requirement to run calls for bios calls.

Call instruction is working now.

I had to implement Push instruction also.

Resolved


## Write Physical Page


WritePhysicalPage is working now ... still not all paths but I had to fix an create many functions around it.
better status now.

Active (to be implemented)
