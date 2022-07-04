```cpp
struct Entry
{
    std::string locale;
    int index;
};

struct LocalizationResource
{
    char localizationCategory;
    std::vector<Entry> entries;
};
```