```cpp
class Header
{
    SResourceHeaderHeader resourceHeaderHeader;
    unsigned int numOfExternalResourceIds;
    unsigned int offsetToFlag;
    unsigned int offsetToFirstFileName;
    unsigned int flag;
    TArray<unsigned int> fileNameOffsets;
    TArray<string> fileNames;
    SHeaderLibrary headerLibrary;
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