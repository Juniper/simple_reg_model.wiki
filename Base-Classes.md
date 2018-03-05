There are 3 important base classes.  
## 1. srm_register
This models a single register having multiple fields.  

## 2. srm_table
This models tables as a sparse array of srm_register.

## 3. srm_base_handle
This is the first argument of all access routines. It holds the 
1. Configuration Options for the access
---------------------------------------------
|Configuration Flag | Default Value | Comment
|-------------------|---------------|--------
| SKIP_READ_DATA_COMPARE | 0  | Skip comparing the dut read data with the model value|
| SKIP_WRITE_DUP_DATA | 0 | Sips the write to the dut if the non volatile fields in the model match the data that is given|

2. Selects the correct adapter to use
The base handle provides virtual functions that the testwriter can override to select the correct adapter for any node.  For example, the following code selects the adapter whose name is "host_adapter".
```
class host_bus_handle extends srm_base_handle;
  `uvm_object_utils(host_bus_handle)

  function new(string name="host_bus_handle");
    super.new(name);
    initialize(.addr_map_name("default"));
  endfunction

  virtual function bit is_correct_adapter(srm_bus_adapter adapter);
    if(adapter.get_name() == "host_bus_adapter") begin
      return 1;
    end else begin
      return 0;
    end
  endfunction
endclass
```