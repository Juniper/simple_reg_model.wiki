Below is the diagram of a srm testbench![](https://github.com/Juniper/simple_reg_model/blob/master/docs/images/Slide8.JPG).

The flow of control is similar to UVM_REG. The test spawns a PIO (Programmed Input/Output) sequence that has a handle to the SRM register model. The model emits generic transaction that are sent to the adapter, which launches the transaction on the agent to drive the native bus.   

However, there are some differences from UVM_REG testbench. 
## 1. No Monitor
The API returns only when the access is completed. Hence there is no monitor block that snoops the bus access and sends it to the register model. This is done since the backdoor access generates no bus transaction and so the usual uvm monitor scheme would no longer work.

## 2. Backdoor Adapter
Backdoor logic should not be part of the register model since it is design specific. Moreover storing an HDL path inside the register model does not work when we have a complicated memory model. It is common for the memory to be tiled, with ECC check bits scattered in the data pattern and so not possible to associate just an HDL path for it.

## 3. Multiple Adapters
It is common for a top-level testbench to have a dozen adapter at different nodes in the register tree. Some of the adapters work by generating a transaction on the internal busses. This is important since it allows the functional test to configure multiple blocks in parallel rather than serialize them through a single host adapter.   
This figure shows a PIO agent from the block level that directly configures block A rather than generate transactions though the host block.