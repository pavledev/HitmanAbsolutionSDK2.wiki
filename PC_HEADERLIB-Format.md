```cpp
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

struct SResourceHeaderHeader
{
    unsigned int m_type;
    unsigned int m_nReferencesChunkSize;
    unsigned int m_nStatesChunkSize;
    unsigned int m_nDataSize;
    unsigned int m_nSystemMemoryRequirement;
    unsigned int m_nVideoMemoryRequirement;
};
```