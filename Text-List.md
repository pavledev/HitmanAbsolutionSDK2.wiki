```cpp
//m_nKey is key and m_aText is value of m_Map hash map in ZTextListData
struct STextListEntry
{
    int m_nKey; //CRC32 hash of string reference.
    int m_nLength;
    ZString m_aText;
};

struct TextList
{
    unsigned int numberOfEntries;
    std::vector<STextListEntry> entries;
};
```