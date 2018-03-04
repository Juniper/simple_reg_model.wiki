The problem with UVM_REG is that it **does not scale with system level testbenches**. It may work for small block level testbenches but if you have a few thousand registers and tables then it quickly becomes unusable.

## 1. Large Memory Footprint  
UVM_REG statically allocates memory for all the registers in the array. In fact, each field value is stored in the data type *uvm_reg_data_t* which needs to be the size of the largest field in the design.   
  
To model embedded memories inside the design, one needs to create a static array of such registers. UVM_REG does provide a **uvm_mem** or **uvm_vreg** class for modeling memories. However, these do not have storage inside them and so require the test writer to create the memory model. Hence I don't consider them to be part of a register model.  

## 2. Factory Registration
All the registers and fields are registered with the factory. Registering with the factory involves at least the following steps.  
1. Creating a static proxy object for each class.
2. Registering it with the factory which means storing it in a list.
   
On create, it would at least do one look up into the associative array to find the proxy object. This slows down the load time of the simulation as a huge number of registers and fields are registered with the factory.

Since registers are generated from XML specification there is no need to override them. Factory registration is only required for constraint classes when implementing constraint randomization. But by mixing the storage and randomization in the same model, prevents this optimization.   

## 3. Confusing API
UVM_REG stores at least 3 values for each field. It has a confusing access API of using "Mirror", "Update" and "Predict" instead of a more natural "read" and "write" API.

## 4. Backdoor Access
UVM_REG implements backdoor by storing the hdl_path as a string inside the register model. However, when we have embedded memories, that are tiled and with ECC bits, creating an hdl string for backdoor is not possible. Moreover, there are various types of memory models used like behavioral, vendor etc and so one needs a clean way to encapsulate this logic.

## 5. Lock/Unlock API
Locking a register model causes the model to check the address map for overlapping access. This is redundant since the register model is auto-generated and so slows down the runtime unnecessarily.
