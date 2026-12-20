\# Project 4 Testing



\## Test 1: Maximum file size



Command: test\_bigfile



Result:

wrote 16523 sectors

done; ok



The file system successfully writes and reads

16,523 sectors using doubly indirect addressing.



\## Test 2: Block deallocation and reuse



Commands:

rm big.file

test\_bigfile



Result:

wrote 16523 sectors

done; ok



The large file was successfully deleted and recreated.

This verifies that the allocated blocks can be reused.



Both tests passed successfully.

