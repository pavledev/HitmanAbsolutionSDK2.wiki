```cpp
TArray<SInterfaceData> interfaceDataArray = entityRef->m_pEntityTypePtrPtr[0]->m_pInterfaceData;
const char* name = interfaceDataArray[0]->m_Type->pTypeInfo->pszTypeName;
```