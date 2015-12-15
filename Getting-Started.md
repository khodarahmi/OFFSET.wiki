### Steps to build your OFFSET!
1. Configure your hardware details by modifying some related macros in settings file (`settings.h`)
2. Implement `DeviceInterface` to manage underlying access to your flash device
3. You are done!

### Configuring hardware
There are some macros in `setting.h` which start with `OF_HW_`, these are hardware specific configurations and you should change them to fit your device specification. Here is the detailed explanation: <br/>
* `OF_HW_BASE_ADDRESS`: This is an unsigned 32 bit number that specifies base address for your filesystem (address of first sector of memory which is used by filesystem). It may be `0`  if you use a dedicated flash chipset for the filesystem or non-zero if want to allocate part of your MCU internal memory space or only part of a external memory space to OFFSET or the address of first sector of your memory is non-zero.
* `OF_HW_PAGE_SIZE`: This is virtual page size in OFFSET. It should be set to size of smallest independently formattable sector of your memory (e.g if your memory sectors are 2KB, you should set it to 2048).
* `OF_HW_METAPAGE_COUNT`: This is a reserved macro, let it be `0` or OFFSET would NOT work correctly.
* `OF_HW_DATAPAGE_COUNT`: This macro specifies number of virtual pages that OFFSET can use to store data. In other word this specifies allowed memory size for your filesystem. The memory address that OFFSET uses ranges from `OF_HW_BASE_ADDRESS` to `OF_HW_BASE_ADDRESS + (OF_HW_METAPAGE_COUNT + OF_HW_DATAPAGE_COUNT) * OF_HW_PAGE_SIZE`.
* `OF_HW_FIRST_DATAPAGE_OFFSET`: This is also reserved, let it be `0` or OFFSET would NOT work correctly.
* `OF_HW_MIN_RW_SIZE`: This is minimum data size that can be read/write to your physical memory with a single command. In most devices it equals to 1, but some other devices may not support single byte read/write operation and use a word (multi-byte) read/write instead. Anyway, OFFSET only supports values 1, 2 or 4 for this macro and if your device does not support independent reading/writing data with these sizes, then unfortunately you can't use OFFSET.
* `OF_HW_MAX_RW_SIZE`: Similarly this is maximum data size that can be read/write to your physical memory with a single command and it also must be 1, 2 or 4. It also must be greater than or equal to `OF_HW_MIN_RW_SIZE`.

### Configuring cache
OFFSET leverages an in-memory caching technique to minimize filesystem access time. Due to the high latency of flash memories (compared to RAM), using OFFSET without a cache would not be a fun experience! (specially when OFFSET grows and fills up with a lot of objects and attributes and you need to iterate on them.)<br/>
Anyway, OFFSET is designed for embedded environments where shortage of hardware resources such as RAM is very common, so it lets you to completely disable caching function and save your RAM for other most important jobs. (although we never suggest it, unless for situations that you store tiny amount of data in your filesystem, rarely access it and almost never need to change it.) To providing more flexibility, it also allows you to choose what level of caching you want to use and you can choose best option to fit your restricts. Some macros are defines in `settings.h` that do this for you:
* `OF_CACHE_L1`: This enables first level of caching and we strongly recommend to enable it. L1 cache uses `OF_SEGMENT_MAX_COUNT / 4` bytes of RAM where default value for `OF_SEGMENT_MAX_COUNT` is `(OF_HW_PAGE_SIZE * OF_HW_DATAPAGE_COUNT) / 16`.
* `OF_CACHE_L2`: This enables second level of caching that uses `OF_SEGMENT_MAX_COUNT / 2` bytes of RAM. If you don't face a hard RAM shortage on your device, we recommend to enable it too.
* `OF_CACHE_L3`: This enables third level of caching that uses `OF_SEGMENT_MAX_COUNT` bytes of RAM. Enable it if memory access time is critical for your purpose and main computations require frequent flash memory access.
* `OF_CACHE_L4`: This enables fourth level of caching that uses `OF_SEGMENT_MAX_COUNT * 2` bytes of RAM. Effect of this level on total performance is not significant, so enable it only if you have extra available RAM.

Please pay attention that enabling level `N+1` requires level `N` to be enabled. The only allowed values for above macros are `1` (enabled) or `0` (disabled).

### Implementing DeviceInterface
`DeviceInterface` is an abstract way to provide required functionalities for OFFSET. It defined as an abstract C++ class and all you need is to implement its virtual methods and then your filesystem is ready to use! Here is method explanations:

##### OF_BOOL isAuthenticated()

##### OF_VOID_PTR getFSCryptContext(OF_ULONG_PTR blockLenBytes, OF_BOOL isEncryption)

##### 

##### 

##### 

### Limitations

