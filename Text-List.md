```cpp
struct Entry
{
    unsigned int unknown;
    unsigned int entryLength;
    std::string entry;
};

struct TELI
{
    unsigned int numberOfEntries;
    std::vector<Entry> entries;
};
```