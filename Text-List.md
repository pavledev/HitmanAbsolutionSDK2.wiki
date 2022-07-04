```cpp
struct STextListEntry
{
    int m_nKey; //Key is CRC32 hash of some string
    int m_nLength;
    char m_aText[1];
};

struct TELI
{
    unsigned int numberOfEntries;
    std::vector<STextListEntry> entries;
};
```