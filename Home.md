# HitmanAbsolutionSDK wiki!

## Resources
### - Header\
[pc_headerlib](https://github.com/pavledev/HitmanAbsolutionSDK/wiki/PC_HEADERLIB-Format)

 - ###Resource Data\
[pc_resourcelib]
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