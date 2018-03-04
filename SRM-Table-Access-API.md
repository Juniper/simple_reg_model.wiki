A table is an array of entries of type srm_register.   

Use the api "entry_at(index)" to retrieve the entry and then we can use the SRM register api.

```
// Write and read from location 100

model.t1.entry_at(100).write(handle, 32'h0);
model.t1.entry_at(100).read(handle, rd_data);
```