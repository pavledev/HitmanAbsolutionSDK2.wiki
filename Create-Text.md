```cpp
string txt = "Hello World!!!";
ZString text = {};
text.m_chars = txt.c_str();
text.m_length = txt.length();

int offsetX = 0, offsetY = 0;

EScreenAnchor screenAnchor = EScreenAnchor::SCREEN_ANCHOR_MIDDLE_CENTER;

float size = 18;

ETextAlignment textAlignment = ETextAlignment::TEXT_ALIGN_CENTER;

ZHUDManager* hudManager = reinterpret_cast<ZHUDManager*>(Globals::g_pHUDManagerSingleton);
static short textID = textID = hudManager->AddText(&text, offsetX, offsetY, screenAnchor, size, 0xFFFFFF, textAlignment, 0, false);
```