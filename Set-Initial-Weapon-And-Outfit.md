```cpp
static ZLevelManager* levelManager = Singletons::GetLevelManager();
SSceneParameters sceneParameters = levelManager->GetSceneParameters();

levelManager->m_SceneTransitionData.BonusOutfit.m_iValue = 0x46730d01;
levelManager->m_SceneTransitionData.BonusOutfit.m_bValid = true;
```