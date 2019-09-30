# Welcome to the Simple-File-System wiki!

This project is based on creation of a simple file system through the mapping of virtual memory to a Txt file.

The project is composed by three main parts: BITMAP, DISKDRIVER and SIMPLEFS.

The BITMAP allows you to take into account whether a block on the disk is free or occupied through the value of the entries that can assume value 0 (if the block is empty/free) or 1 (if the block is occupied/written).
For the BITMAP it was necessary to create four functions:

1) "Bitmap_blockToIndex", converts the index of a block into an index for the array of entries;
2) "Bitmap_indexToBlock", converts a bit into a linear index;
3) "Bitmap_get", returns the index of the first bit with a given status;
4) "Bitmap_set", sets the bit of a given index to a given status.

For more information on BITMAP see bitmap.c and bitmap.h .

The DISKDRIVER allows you to map virtual memory to a file that is already present or not, read a block, write a block, free a block, obtain a free block or update a block.
For the DISKDRIVER it was necessary  to create seven functions:

1) "DiskDriver_init", performs all the preliminary operations on the file to be able to use it as a file system;
2) "DiskDriver_readBlock", reads a block in a given position;
3) "DiskDriver_writeBlock", writes a block in a given position(it mustn't be occupied) and alters the BITMAP;
4) "updateBlockDisk", updates a block in a given position by overwriting it;
5) "DiskDriver_getFreeBlock", returns the first free block starting by a given position;
6) "DiskDriver_flush", necessary to flushing mmaps;
7) "DiskDriver_freeBlock", frees a block in a given position and alters the BITMAP.

For more informations on DISKDRIVER see diskdriver.h and diskdriver.c .

The SIMPLEFS is the heart of the project. 
Through the combination of the BITMAP, the DISKDRIVER and the structurs defined in simplefs.h it's possible to simulate the operations carried out on a normal file-system.
For the SIMPLEFS it was necessary to create fourteen functions:

1)  "SimpleFS_init", initializes a file system on an already made disk;
2)  "SimpleFS_format", creates the top-level directory and frees the bitmap;
3)  "SimpleFS_createFile", creates a file on a given directory;
4)  "SimpleFS_readDir", reads the content of a given directory;
5)  "SimpleFS_openFile", opens a file for a read operation or a write operation;
6)  "SimpleFS_close", closes a filehandle of a file necessary to manipulate it;
7)  "SimpleFS_read", reads the content of a file;
8)  "SimpleFS_write", writes something on a file;
9)  "SimpleFS_seek", permits to write a file in different position;
10) "SimpleFS_changeDir", permits to change a directory;
11) "SimpleFS_mkDir", creates a new directory in a given directory;
12) "SimpleFS_remove", permits to remove from the disk a file or a directory;
13) "SimpleFS_removeFile", performs the operation to delete a file;
14) "SimpleFS_removeDir", performs the operation to delete a directory(only if it's empty).

For more information on SIMPLEFS see simplefs.h, simplefs.c and simplefs_test.c for a shell simulation.



