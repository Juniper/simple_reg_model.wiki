The default behavior of access for srm_register is shown below.

| Task | Example | Effect on DUT | Effect On Model |
|------|---------|---------------|-----------------|
| write | model.r1.write(handle, 32'h0) | Write the value to DUT | Update the values |
| read | model.r1.read(handle, rd_data) | Read the value from DUT | Checks that the nonvolatile fields match and updates the volatile fields.|

| Function | Example | Effect on DUT | Effect On Model |
|------|---------|---------------|-----------------|
| set | model.r1.set(32'h0) | No Effect | Update the values |
| get | model.r1.get() | No Effect |Read from the model.|

The default behavior can be modified depending on the flag settings in the *srm_base_handle*.