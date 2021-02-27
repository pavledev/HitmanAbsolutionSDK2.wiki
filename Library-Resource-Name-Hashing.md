```cpp
ZResourceID idLibrary = {};
idResource->GetRoot(&idLibrary);

ZString lower = {};
idLibrary.m_uri->ToLower(&lower);

ZString* lower = ZString::ToLower(&v12, (ZString *)&hash);
unsigned __int64 hash = Compute64bitsMD5(lower);

ZRuntimeResourceID *result;
result->m_IDHigh = ZResourceID::GetIndexInLibrary(idResource) & 0xFFFFFF | 0x80000000;
result->m_IDLow = has;
```