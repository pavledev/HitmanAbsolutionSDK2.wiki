```
__int16 AddText(ZString* sText, int nOffsetX, int nOffsetY, EScreenAnchor eScreenAnchor, float nSize, unsigned int nColor, ETextAlignment eTextAlign, float nDuration, bool bForce);

ZHUDManager* hudManager = reinterpret_cast<ZHUDManager*>(Globals::g_pHUDManagerSingleton);
static short textID = textID = hudManager->AddText(&text, offsetX, offsetY, screenAnchor, size, color2, textAlignment, 0, false);
```

To remove text:
```
void RemoveText(__int16 nTextID);

hudManager->RemoveText(textID);
```