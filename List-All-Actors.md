```cpp
static ZActorManager* actorManager = reinterpret_cast<ZActorManager*>(Globals::g_pActorManagerSingleton);

for (unsigned int i = 0; i < actorManager->m_aliveActors.Size(); i++)
{
    ZActor* actor = actorManager->m_aliveActors[i];
}
```