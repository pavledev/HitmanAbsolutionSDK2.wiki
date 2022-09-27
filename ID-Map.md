```cpp
struct IDMap
{
    SResourceHeaderHeader resourceHeaderHeader;
    TArray<ZString> entries; //Entry format: |MD5 hash| resource id 
};
```