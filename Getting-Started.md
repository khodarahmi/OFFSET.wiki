### Steps to build your OFFSET!
1. Configure your hardware details by modifying some related macros in settings file (`settings.h`).
2. Implement `DeviceInterface` to manage underlying access to your flash device.
3. You are done!

### Configuring hardware
There are some macros in `setting.h` which start with `OF_HW_`, these are hardware specific configurations and you should change them to fit your device specification. Here is the detailed explanation: <br/>
* `OF_HW_BASE_ADDRESS`: This is an unsigned 32 bit integer that specifies base address for your filesystem (address of first sector of memory which is used by filesystem). It may be `0`  if you use a dedicated flash chipset for the filesystem, or non-zero if want to allocate part of your MCU's internal memory, or only part of an external memory space, or if the address of first sector of your memory is non-zero.
* `OF_HW_PAGE_SIZE`: This is virtual page size in OFFSET. It should be set to size of smallest independently formattable sector of your memory (e.g if your memory sectors are 2KB, you should set it to 2048).
* `OF_HW_METAPAGE_COUNT`: This is a reserved macro, let it be `0` or OFFSET would NOT work correctly.
* `OF_HW_DATAPAGE_COUNT`: This macro specifies number of virtual pages that OFFSET can use to store data; In other word this specifies allowed memory size for your filesystem. The memory address that OFFSET uses ranges from `OF_HW_BASE_ADDRESS` to `OF_HW_BASE_ADDRESS + (OF_HW_METAPAGE_COUNT + OF_HW_DATAPAGE_COUNT) * OF_HW_PAGE_SIZE`.
* `OF_HW_FIRST_DATAPAGE_OFFSET`: This is also reserved, let it be `0` or OFFSET would NOT work correctly.
* `OF_HW_MIN_RW_SIZE`: This is minimum data size that can be read/write to your physical memory with a single command. In most devices it equals to `1`, but some other devices may not support single byte read/write operation and use a word (multi-byte) read/write instead. Anyway, OFFSET only supports values `1`, `2` or `4` for this macro and if your device does not support independent reading/writing data with one of these sizes, then unfortunately you can't use OFFSET (or you need to customize it by yourself).
* `OF_HW_MAX_RW_SIZE`: Similarly this is maximum data size that can be read/write to your physical memory with a single command and it also must be 1, 2 or 4. It also must be greater than or equal to `OF_HW_MIN_RW_SIZE`.

### Configuring cache
OFFSET leverages a RAM-based caching technique to minimize filesystem access time. Due to the high latency of flash memories (compared to RAM), using OFFSET without a cache would not be a fun experience! (specially when OFFSET grows and fills up with a lot of objects and attributes that you need to iterate on them.)<br/>
Anyway, OFFSET is designed for embedded environments where shortage of hardware resources such as RAM is very common, so it lets you to completely disable caching function and save your RAM for other most important jobs. (although we never suggest it, unless for situations that you store tiny amount of data in your filesystem, rarely access it and almost never need to change it.) To providing more flexibility, it also allows you to choose what level of caching you want to use and you can choose best option to fit your restricts and requirements. Some macros are defines in `settings.h` that do this for you:
* `OF_CACHE_L1`: This enables first level of caching and we strongly recommend to enable it. L1 cache uses `OF_SEGMENT_MAX_COUNT / 4` bytes of RAM where default value for `OF_SEGMENT_MAX_COUNT` is `(OF_HW_PAGE_SIZE * OF_HW_DATAPAGE_COUNT) / 16`. (In other word, for a 100KB filesystem you will need 1600 bytes of RAM.)
* `OF_CACHE_L2`: This enables second level of caching that uses `OF_SEGMENT_MAX_COUNT / 2` bytes of RAM. If you don't face a hard RAM shortage on your device, we recommend to enable it too.
* `OF_CACHE_L3`: This enables third level of caching that uses `OF_SEGMENT_MAX_COUNT` bytes of RAM. Enable it if memory access time is critical for your purpose and main computations require frequent flash memory access.
* `OF_CACHE_L4`: This enables fourth level of caching that uses `OF_SEGMENT_MAX_COUNT * 2` bytes of RAM. Effect of this level on total performance is not significant, so enable it only if you have extra available RAM.

Please pay attention that enabling level `N+1` requires level `N` to be enabled. The only allowed values for above macros are `1` (enabled) or `0` (disabled).

### Implementing DeviceInterface
`DeviceInterface` is an abstract way to provide required functionalities for OFFSET. It defined as an abstract C++ class and all you need is to implement its virtual methods and then your filesystem is ready to use! Here is method explanations:

##### `OF_BOOL isAuthenticated()`
There are two access levels for objects in OFFSET: public and private. Public objects are accessible by everyone and can be created, modified or deleted without any privilege checking, but private objects are only accessible by authorized users and they are invisible to outside world before authentication. (Anyway, OFFSET does not offer a user-specific access mechanism for each file and it should be handled outside of filesystem if required.) In order to validate user authentication, you may implement any arbitrary mechanism that is out of scope of OFFSET, the only thing that OFFSET cares about is result of authentication that should be returned as result of `OF_BOOL isAuthenticated()` method. This method should return true if user access is granted, false otherwise.

##### `OF_VOID_PTR getFSCryptContext(OF_ULONG_PTR blockLenBytes, OF_BOOL isEncryption)`
OFFSET supports encrypted file store/restore at filesystem level and so its a safe choice for storing sensitive data such as passwords and other credentials. You may use any arbitrary block cipher algorithm (such as AES, DES, 3DES, etc) to encrypt or decrypt your data. Any time OFFSET needs to encrypt or decrypt a file, it calls `getFSCryptContext` method and specifies type of operation (encryption or decryption) using `isEncryption` boolean paramter. Then it expects to get a pointer to cryptographic algorithm's context, in addition to the length of data block for that cryptographic algorithm. This method returns encryption/decryption context or `NULL_PTR` if no encryption/decryption allowed. It should also set algorithm block length in bytes in `blockLenBytes` parameter.

##### `OF_BOOL doFSCrypt(OF_VOID_PTR ctx, OF_BYTE_PTR inputBlock, OF_BYTE_PTR outputBlock)`
OFFSET does encrypts/decrypts data by calling this method and sending context pointer and input and output data block buffers into it. This method should return true if succeed or false in the case of failure. Both `inputBlock` and `outputBlock` are allocated by OFFSET and you should not reallocate or free them with your implementation. Just reading/writing operations for these buffers is legal. Length of each buffer is same as `blockLenBytes` that you already specified in `getFSCryptContext` method.

##### `OF_VOID freeFSCryptContext(OF_VOID_PTR ctx)`
This method simply cleans up and frees allocated memory for given context.

##### `OF_UINT writeMetaData(OF_METADATA_HANDLE hMetaData, const OF_VOID_PTR data, OF_UINT len)`
Fault tolerance is one of OFFSET features. It can detect and repair broken data in the case of power failures. But in order to do that, you should implement two `writeMetaData` and `readMetaData` methods correctly (although its not mandatory and you can simply return 0 in the body of function to ignore this functionality).<br/>
As its name implies, `writeMetaData` writes some (small amount of) data anywhere outside of filesystem memory scope (e.g. in non-volatile registers or EEPROM memory section of MCU). Each metadata is distinguished by a unique handle that OFFSET sends to the method in `hMetaData` parameter. In addition to that handle, a pointer to the data to be written and length of data are other parameters for this method. This method should return number of real written bytes.

##### `OF_UINT readMetaData(OF_METADATA_HANDLE hMetaData, OF_VOID_PTR data, OF_UINT pLen)`
`readMetaData` is complement of `writeMetaData` method and is used to read metadata from outside of filesystem environment. `hMetaData` is unique handle of metadata, `data` is a pointer to already allocated buffer (that you should not reallocate or free it) and `pLen` is length of given buffer. This method should return number of real readed bytes.

##### `OF_VOID flush()`
By calling this method, you should write and finalize any possible unsaved changes into physical memory.

##### `OF_INT read(OF_BYTE_PTR data, OF_INT len)`
This is one of the most critical methods for OFFSET, so try to implement it efficiently. This reads maximum length of `len` bytes from current read position of physical memory into `data` buffer and returns number of readed bytes.

##### `OF_VOID write(const OF_BYTE_PTR data, OF_INT len)`
Similar to `read`, this method writes `data` buffer with given `len` into current write position of the physical memory and returns number of really written bytes.

##### `OF_VOID markg(OF_ULONG_PTR _rPos)`
This method marks current read (get) position of physical memory. (Fills up `_rPos` with current read position.)

##### `OF_VOID markp(OF_ULONG_PTR _wPos)`
This method marks current write (put) position of physical memory. (Fills up `_wPos` with current write position.)

##### `OF_VOID restoreg(OF_ULONG _rPos)`
This method restores current read (get) position to given read position in `_rPos` parameter.

##### `OF_VOID restorep(OF_ULONG _wPos)`
This method restores current write (put) position to given write position in `_wPos` parameter.

##### `OF_VOID seekg(OF_INT len, OF_BOOL fromBegin = OF_FALSE)`
This method causes to jump `len` bytes from current read position or from memory base address. (Depends on `fromBegin` parameter value.)

##### `OF_VOID seekp(OF_INT len, OF_BOOL fromBegin = OF_FALSE)`
This method causes to jump `len` bytes from current write position or from memory base address. (Depends on `fromBegin` parameter value.)

##### `OF_BOOL canFormatSector(OF_UINT sectorIndex, OF_BOOL allowFormatAllSectorVirtualPages)`
This method returns true if sector which specified by `sectorIndex` is formattable, false otherwise. `allowFormatAllSectorVirtualPages` indicates that if specified sector contains more than one virtual page,
then formatting those pages is allowed or not, so for single page sectors it can be ignored.

##### `OF_BOOL formatSector(OF_UINT sectorIndex)`
This method formats hardware sector which specified by `sectorIndex` parameter. It clears all data in that sector and prepares it for reuse with OFFSET.

##### `OF_UINT getSectorSize(OF_UINT sectorIndex)`
This method returns size of hardware sector which specified by `sectorIndex` parameter.

##### `OF_VOID enableIRQ()`
This method re-enables Interrrupt Requests of the device and is called by OFFSET whenever it terminated an atomic operation.

##### `OF_VOID disableIRQ()`
This method disables Interrrupt Requests of the device and is called by OFFSET whenever it wants to do an atomic operation that should not be interrupted.

##### `OF_VOID_PTR malloc(OF_ULONG size)`
This method allocates a `size` byte block of memory and return pointer to begining of allocated block.

##### `OF_VOID_PTR realloc(OF_VOID_PTR mem, OF_ULONG newSize)`
This method resizes a block of memory to `newSize` bytes and return pointer to begining of new block.

##### `OF_VOID free(OF_VOID_PTR mem)`
This method frees given block of memory.

##### `OF_VOID memset(OF_VOID_PTR dst, OF_BYTE value, OF_ULONG size)`
This method fills `size` bytes of `dst` buffer with given `value`.

##### `OF_VOID memcpy(OF_VOID_PTR dst, const OF_VOID_PTR src, OF_ULONG size)`
This method copies `size` bytes of `src` buffer into `dst` buffer.

##### `OF_INT memcmp(const OF_VOID_PTR dst, const OF_VOID_PTR src, OF_ULONG size)`
This method compares `size` bytes of two given blocks of memory (`dst` and `src`) and returns the result.

### General notes
In OFFSET, each data entity is known as an object. Each object is know with its unique 16-bits handle and has at least one attribute. Each attribute is a tuple with a type clause (16 bits), a length clause (32 bits) and it may have a value clause (if its length is non-zero).
OFFSET class implements an object-based filesystem and exposes some functions in order to create object, modify or delete object attributes and deleting objects if required.
For more details please take a look at `test.cpp` in test folder of project source code.
