```cpp
struct DataPatch
{
    unsigned int entryCount;
    TArray<SPatchFileData> patchFilesData;
    TArray<SPatchOperation> patchOperations;
    TArray<TArray<unsigned char>> patchedData;
};

struct SPatchFileData
{
  unsigned long long nResourceID;
  unsigned int nFirstOperationOffset;
  unsigned int nOperationCount;
};

struct SPatchOperation
{
  unsigned int nFilePosition;
  unsigned int nDeleteCount;
  unsigned int nPatchDataPosition;
  unsigned int nPatchDataSize;
};
```