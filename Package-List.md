```cpp
class SPackageListData
{
    TArray<SPackageListDataFolder> folders;
};

class SPackageListDataFolder
{
    ZString name;
    TArray<SPackageListDataSection> sections;
};

class SPackageListDataSection
{
    TArray<ZString> sceneResourceIDs;
    TArray<ZString> resources;
};
```