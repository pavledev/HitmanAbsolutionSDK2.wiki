```cpp
struct SWFF
{
    unsigned char unknownValue;
    unsigned int dataOffset;
    std::string filePath;
    void* data; //DDS, PNG and SWF
};
```