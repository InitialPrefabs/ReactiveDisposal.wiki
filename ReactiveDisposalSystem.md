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
ECS framework does is unlink all `IComponentData`s and default the entity into a free list so that it can be reused later.

See information about [BlobProxy](BlobProxy) to understand how `UnmanagedMemTag` is attached to the entity.

## Limitations and Caveats

For each unmanaged type you create, you must create a subsequent system to release that memory. This _does_ mean that your 
project can be "verbose" since I only allow 1 type to be disposed of systematically.

### Why not create a ReactiveDisposalSystem<T, U, V> etc?

I think going that route is a reasonable route so that multiple components that are linked to entities can be disposed 
of simultaneously. 

The downside is ensuring thread safety on the components and making sure that no two systems try to dispose the exact 
same entities.

## Update Schedule

The disposal system runs in the `PresentationGroup` under the `DisposalGroup`. Ideally, the disposal group should be the 
last system to run such that during the next frame, the entity is properly disposed of.
