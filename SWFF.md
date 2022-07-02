```cpp
struct SWFF
{
    unsigned char firstCharacterOfExtension;
    unsigned int dataOffset;
    std::string filePath;
    void* data; //DDS, PNG and SWF
};
```