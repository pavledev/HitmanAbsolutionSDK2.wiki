```cpp
struct STextListEntry
{
    int m_nKey;
    int m_nLength;
    char m_aText[1];
};

struct TELI
{
    unsigned int numberOfEntries;
    std::vector<STextListEntry> entries;
};
```