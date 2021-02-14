# HitmanAbsolutionSDK wiki!

## Resources
 - Header (pc_headerlib)
```
class SHeaderLibrary
{
  TArray<SHeaderLibraryChunk> chunks;
  TArray<ZString> externalResourceIds;
  __int64 ridSource;
};

class SHeaderLibraryChunk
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

 - Resource Data (pc_resourcelib)
```
struct __cppobj ZResourceLibraryInfo
{
  TArray<int> m_StreamingStates;
  ZResourceStub *m_pLibraryStub;
  ZResourceID m_ResourceID;
  ZRuntimeResourceID m_MapResourceID;
  ZRuntimeResourceID m_SourceResourceID;
  TArray<SResourceLibraryEntry> m_Entries;
  char m_Flags;
  unsigned int m_nStartFilePosition;
  TArray<unsigned int> m_EntryFilePositions;
  TArray<ZString> m_Languages;
  int m_LocalizationCategory;
};
```