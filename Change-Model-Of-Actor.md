```cpp
ZResourceManager* resourceManager = Singletons::GetResourceManager();
ZActorManager* actorManager = Singletons::GetActorManager();

ZActor* actor = actorManager->m_aliveActors[0]->m_pInterfaceRef;
ZResourcePtr primResourcePtr = resourceManager->LoadResource(runtimeResourceID);

actor ->GetGeomEntityPtr()->ChangePrimitiveResourcePtr(resourcePtr);
```