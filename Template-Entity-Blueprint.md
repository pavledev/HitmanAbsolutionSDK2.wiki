```cpp
struct STemplateEntityBlueprint
{
    int rootEntityIndex;
    TArray<STemplateSubEntityBlueprint> entityTemplates;
    TArray<SEntityTemplatePinConnection> pinConnections;
    TArray<SEntityTemplatePinConnection> inputPinForwardings;
    TArray<SEntityTemplatePinConnection> outputPinForwardings;
};
```