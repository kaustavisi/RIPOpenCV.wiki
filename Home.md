### Changes made on 27th July
Commit details: `8620f2bfdc32d9c4010a4ef7cba1a20cfa309e6a` and `d79da324a366aba1d4d98f279693eb285c99e613`

Changes made are the following:

1. Attributes of the rip object is modified. Now "cvdim" attribute contains three elements: nrow, ncol and nchannels. 
2. Therefore depth does not have any meaning now. So all functions that required user input of depth beforehand, are modified. So user input of depth is no more required. 
3. `borderType` is introduced, wherever applicable, which was previously ignored.