```cpp
struct IDMap
{
    SResourceHeaderHeader resourceHeaderHeader;
    TArray<ZString> entries; //Entry: |MD5 hash| resource id 
};
```