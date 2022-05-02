```cpp
struct ChartType
{
    unsigned int entryCount;
    void* referenceIndices;
    unsigned int randomNumber; //It's offset is used for calculating offset of last animation name
    void* animationNameOffsets;
    void* names;
};
```