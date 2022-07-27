```cpp
struct BinaryDataHeader
{
    string magic; //BIN2 (PC) and BIN1 (XBOX, PS3 and PS4)
    Flags flags;
    unsigned char alignment;
    unsigned char sectionsCount;
    unsigned char unused_byte;
    unsigned char dataLength0;
    unsigned char dataLength1;
    unsigned char dataLength2;
    unsigned char dataLength3;
    int unused_dword;
    void* data;
    map<SCustomSectionHeader, void*> sections;
};

struct Resource
{
    BinaryDataHeader binaryDataHeader;
    void* data;
    map<SCustomSectionHeader, void*> sections;
};
```