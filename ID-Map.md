```cpp
struct IDMap
{
    SResourceHeaderHeader resourceHeaderHeader;
    std::vector<std::string> entries; //Entry format: |MD5 hash| resource id 
};
```