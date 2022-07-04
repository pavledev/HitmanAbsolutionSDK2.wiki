```cpp
struct Entry
{
    std::string locale;
    int index;
};

struct MultiLanguageResource
{
    char localizationCategory;
    std::vector<Entry> entries;
};
```