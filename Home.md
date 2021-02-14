# HitmanAbsolutionSDK wiki!

## Resources
 - Header (pc_headerlib)
```
struct __cppobj SHeaderLibrary
{
  TArray<SHeaderLibraryChunk> chunks;
  TArray<ZString> externalResourceIds;
  __int64 ridSource;
};

struct __cppobj TArray<SHeaderLibraryChunk>
{
  SHeaderLibraryChunk *m_pStart;
  SHeaderLibraryChunk *m_pEnd;
  SHeaderLibraryChunk *m_pLast;
};
```