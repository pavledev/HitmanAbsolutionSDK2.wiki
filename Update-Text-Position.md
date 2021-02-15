```cpp
int offsetX = 0, offsetY = 0;

ZHUDManager* hudManager = reinterpret_cast<ZHUDManager*>(Globals::g_pHUDManagerSingleton);
hudManager->SetText(textID, offsetX , offsetY, false);
```