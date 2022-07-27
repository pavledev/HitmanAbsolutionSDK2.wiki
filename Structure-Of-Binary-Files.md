```cpp
struct BinaryBulkDataHeader
{
    string magic; //BIN2 (PC) and BIN1 (XBOX, PS3 and PS4)
    Flags flags;
    unsigned char alignment;
    unsigned char numberOfCustomDataSections;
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
    BinaryBulkDataHeader binaryBulkDataHeader;
    TArray<unsigned char> dataSection;
    TArray<CustomDataSection> sections;
};

struct CustomDataSection
{
    SCustomSectionHeader customSectionHeader;
    TArray<unsigned char> customSectionData;
};

struct SCustomSectionHeader
{
    unsigned int guid;
    unsigned int length;
};
```