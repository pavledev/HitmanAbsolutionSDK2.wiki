```cpp
struct Resource
{
    string magic; //BIN2 and BIN1
    char unk1;
    unsigned char alignment;
    unsigned char sectionsCount;
    char unk2;
    unsigned int dataSize; //Big endian
    int unk3;
    void* data;
    map<SCustomSectionHeader, void*> sections;
};
```