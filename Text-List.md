```cpp
//m_nKey is key and m_aText is value of m_Map hash map in ZTextListData
struct STextListEntry
{
    int m_nKey; //Key is CRC32 hash of string reference.
    int m_nLength;
    char m_aText[1];
};

struct TELI
{
    unsigned int numberOfEntries;
    std::vector<STextListEntry> entries;
};
```