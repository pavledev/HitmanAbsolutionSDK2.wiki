```cpp
STypeID* typeID = TTypeIDHelper<TypeName>::GetTypeID();
ZEntityType** type = action->m_Object.QueryInterfacePtr(typeID);
TypeName* item = reinterpret_cast<TypeName*>(type);
```
Example:
```cpp
STypeID* typeID = TTypeIDHelper<IHM5Item>::GetTypeID(0xA9670);
ZEntityType** type = action->m_Object.QueryInterfacePtr(typeID);
IHM5Item* item = reinterpret_cast<IHM5Item*>(type);
```