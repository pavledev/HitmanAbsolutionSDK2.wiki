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

struct __cppobj SHeaderLibraryChunk
{
  ZString sLibraryID;
  unsigned int nOffset;
  char nFlags;
  unsigned int localizationCategory;
  TArray<ZString> sLanguages;
  TArray<int> states;
  TArray<TArray<unsigned char> > resourceHeaders;
  TArray<unsigned int> ridMappingIndices;
  TArray<unsigned __int64> ridMappingIDs;
};
```