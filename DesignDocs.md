# Design

## API/Library stacks

ts_mruby calls [atscppapi](https://github.com/apache/trafficserver/tree/master/lib/atscppapi), wrapped TS API by C++ classes basically.

![stack](images/stack.png)

## Thread shared/local Data

All of thread share mruby scirpts as string. And each thread has own mruby VM(mrb_state) and RProc's poinging to compiled code.
![Thread and data](images/threads_and_data.png)