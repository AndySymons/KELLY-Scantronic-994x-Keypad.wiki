I have found no documentation or online help for these errors. Here are some that I encountered and what I made of them. 

These error messages are all prefixed "srd: " (Sigrok decode)

| Message | Meaning / steps to rectify | Notes / References | 
|---------|----------------------------|-------|
| ModueleNotfoundError: Failed to load decoder xxx: import by name failed: No module named 'xxx' | If the decoder is in the directory, then probably the directory location is not correct. Set the environment variable: `$ export SIGROKDECODE_DIR='/path/to/decoders'` | |
| Protocol decoder xxx annotation row x references invalid class y | y must be a valid index into the 'annotations' list, starting at 0 | [Protocol decoder API](https://sigrok.org/wiki/Protocol_decoder_API) |
| Failed to load decoder xxx: annotation class/row IDs contain duplicates | Ids must be unique within 'annotations', 'annotation_rows' _and across both of these_  | [Protocol decoder API](https://sigrok.org/wiki/Protocol_decoder_API) | 
| Protocol decoder SAKIP annotation_rows tuples must have a tuple of numbers as 3rd element | If you only have one element in the tuple, you need a comma to show that it is a tuple, e.g. `('bits', 'Bits', (5,)),` | |  