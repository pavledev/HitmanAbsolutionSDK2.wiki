```cpp
static ZLevelManager* levelManager = Singletons::GetLevelManager();
ZResourceManager* resourceManager = Singletons::GetResourceManager();

ZHitman5* player = levelManager->GetHitman().GetRawPointer();
ZResourcePtr primResourcePtr = resourceManager->LoadResource(runtimeResourceID);

player->GetGeomEntityPtr()->ChangePrimitiveResourcePtr(resourcePtr);
```