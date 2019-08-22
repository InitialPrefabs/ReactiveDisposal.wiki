# ReactiveDisposalSystem

The ReactiveDisposalSystem is an abstract JobComponentSystem class which only acts on entities with 
`ISystemStateComponentData` and `IDisposable` components.

## How does the ReactiveDisposalSystem "know" when to release the unmanaged memory?

For unmanaged memory to remain in memory, there must be two components linked to the entity:

* some struct which is an `ISystemStateComponentData` and `IDisposable`
* a tag known as `UnmanagedMemTag`

If both components are linked to the entity, the disposal job will not run. When the `UnmanagedMemTag` _is removed_, 
then the `DisposalJob` will kick in and release the unmanaged memory. The system does rely on an `EntityCommandBufferSystem` 
to ensure that the `ISystemStateComponentData` is properly removed and the entity can finally be destroyed.

You don't have to remove the `UnmanagedMemTag` yourself. When we schedule a destruction of an entity, what Unity's 
ECS framework does is unlink all IComponentDatas and default the entity into a free list so that it can be reused.
