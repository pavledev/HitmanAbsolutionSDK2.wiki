```cpp
struct SResourceIndexFolder
{
    ZString name;
    TArray<int> resourceIndices;
};

struct SResourceIndex
{
    TArray<SResourceIndexFolder> folders;
};
```