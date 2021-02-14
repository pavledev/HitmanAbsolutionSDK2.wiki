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

struct __cppobj SResourceLibraryEntry
{
  ZResourceStub *pStub;
  unsigned int nDataSize;
};
```