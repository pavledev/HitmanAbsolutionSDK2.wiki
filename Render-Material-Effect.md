```cpp
struct RenderMaterialEffect
{
    unsigned int effectDataOffset;
    unsigned int effectDataSize;
    unsigned long long unknown; //Seems that it's always 0
    void* effectData;
};
```