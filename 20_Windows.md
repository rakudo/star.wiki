# Windows

## MAX_PATH
As `Rakudo Star` is just **Rakudo PLUS some modules**, it's core problems are inherited from Rakudo or Rakudo's dependencies, like MoarVm, NQP, ...

There are plenty "Windows MAX_PATH" issues reported around Rakudo, it's dependencies and tool chain. Please find some below:
- https://github.com/rakudo/star/issues/194
  - https://github.com/rakudo/rakudo/issues/5252
  - https://github.com/MoarVM/MoarVM/issues/1743
  - https://github.com/ugexe/zef/issues/452

There are also some pull requests and fixes, which should address this issue(s). See:
- https://github.com/MoarVM/MoarVM/pull/1745
- https://github.com/MoarVM/MoarVM/pull/1776


Conclusion, the Windows MAX_PATH issue is inherited and needs to be fixed in the upper layers.
