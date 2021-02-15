```cpp
static ZHitman5* GetLocalPlayer()
{
    static ZLevelManager* levelManager = reinterpret_cast<ZLevelManager*>(Globals::g_pLevelManagerSingleton);
    
    if (!levelManager)
    {
        return nullptr;
    }

    ZHitman5* player = levelManager->m_rHitman.m_pInterfaceRef;

    return player;
}
```