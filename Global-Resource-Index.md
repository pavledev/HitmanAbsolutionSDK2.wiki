```cpp
struct SResourceInstanceInfo
{
    unsigned int m_MaxNumElements;
    unsigned int m_RequestedNumElements;
    TResourcePtr<IEntityBlueprintFactory> m_pBluePrint;
    TArray<SRigidBodyElement> m_aElements;
};
```