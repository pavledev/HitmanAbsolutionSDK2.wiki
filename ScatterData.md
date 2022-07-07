```cpp
struct SScatterDataResource
{
    SScatterDataHeader m_sDataHeader;
    SScatterPackedMaterial *m_asMaterialHeaders;
    SScatterPackedInstance **m_apInstancePointers;
};
```