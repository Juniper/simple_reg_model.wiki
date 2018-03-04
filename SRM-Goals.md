## 1. Scalable 
SRM is designed to scale large system level testbenches. Hence it needs to model registers and table in a memory efficient manner. 

## 2. Factory Registration Optional
SRM models fields, registers, and tables as plain system verilog classes. It provides a separate hierarchy of constraint classes in a separate package that registers with the uvm_factory. For block-level testbenches, using constraint random, the testwriter can include this constraint package. At system level testbenches, it is common to have a more system level API. In such cases, the test writer does not need to include all the constraint classes and so does not pay for the work to register with the factory.   

Allowing the test writer to choose the constraint classes to include, makes a more scalable solution rather than registering every class in the register model as implemented in UVM_REG.   

## 2. Simple & Concise API
SRM stores a single value for each field. Hence it supports a more natural API of read and write tasks.

## 4. Backdoor Access
SRM is agnostic of the type of access. Hence the testbench has an adapter class for backdoor just like other access types.

## 5. No Lock/Unlock API
SRM does not need a lock and unlock api.