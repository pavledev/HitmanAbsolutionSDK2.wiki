```cpp
struct SWFF
{
    unsigned char firstCharacterOfExtension; //d for dds, p for png, s for swf
    unsigned int dataOffset;
    std::string resourceID;
    void* data; //DDS, PNG and SWF
};
```