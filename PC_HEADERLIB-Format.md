```cpp
class HeaderLibrary
{
    SResourceHeaderHeader resourceHeaderHeader;
    unsigned int numberOfReferences;
    unsigned int flagOffset;
    unsigned int firstResourceIDOffset;
    unsigned int flag;
    TArray<unsigned int> resourceIDOffsets;
    TArray<string> resourceIDs;
    SHeaderLibrary headerLibrary;
};

/*
* m_nSystemMemoryRequirement is -1 for headerlibs
* m_nSystemMemoryRequirement is equal to size of data section for resources that have BIN2 header
* and it's -1 for resources that don't have BIN2 header
*/
struct SResourceHeaderHeader
{
    unsigned int m_type;
    unsigned int m_nReferencesChunkSize;
    unsigned int m_nStatesChunkSize;
    unsigned int m_nDataSize;
    unsigned int m_nSystemMemoryRequirement;
    unsigned int m_nVideoMemoryRequirement;
};

class SHeaderLibrary
{
    TArray<SHeaderLibraryChunk> chunks;
    TArray<ZString> externalResourceIds;
    long long ridSource;
};

struct SHeaderLibraryChunk
{
    ZString sLibraryID;
    unsigned int nOffset;
    char nFlags;
    unsigned int localizationCategory;
    TArray<ZString> sLanguages;
    TArray<int> states;
    TArray<TArray<unsigned char> > resourceHeaders;
    TArray<unsigned int> ridMappingIndices;
    TArray<unsigned long long> ridMappingIDs;
};
```