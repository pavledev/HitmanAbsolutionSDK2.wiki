```cpp
struct IDMap
{
    SResourceHeaderHeader resourceHeaderHeader;
    TArray<std::string> entries; //Entry format: |MD5 hash| resource id 
};
```