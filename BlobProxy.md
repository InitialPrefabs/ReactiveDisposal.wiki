# Blob Proxy

## What are blobs?

Blobs are pointer based data structures which are compact and allows you to store complex data inside them. By complex, 
I mean you can store managed data structures.

## What are blob proxies?

To construct a blob and store them as an `ISystemComponentData`, a `BlobProxy` is a MonoBehaviour which constructs the 
blob for you and inserts it into a `ISystemStateComponentData`. This workflow supports Unity's Conversion Workflow.

Let's say we wanted to store a complex object like a scriptable object: `Bucket`. 

```
public class Bucket : ScriptableObject {
    public int Size;
}

public struct BucketRefWrapper {
    public Bucket Value;
}

public struct BucketPtr {
    public BlobPtr<BucketRefWrapper> Ptr;
}

public struct BucketBlob : ISystemStateComponentData, IDisposable {
    public BlobAssetReference<BucketPtr> BlobAsset;

    // Short hand because BlobAssetReferences stores nested pointers
    public Bucket Bucket => BlobAsset.Value.Ptr.Value.Value;

    public void Dispose() {
        if (BlobAsset.IsCreated) BlobAsset.Release();
    }
}

public class BucketBlobProxy : BaseBlob<BucketPtr> {

    public Bucket Bucket;

    protected override BlobAssetReference<BucketPtr> ConstructBlob() {
        var builder = new BlobBuilder(Allocator.Temp);
        ref var root = ref builder.ConstructRoot<BucketPtr>();

        ref var wrappedBucket = ref builder.Allocate(ref root.Ptr);
        wrappedBucket.Value = Bucket;

        var blobAsset = builder.CreateAssetReference<BucketPtr>(Allocator.Persistent);
        builder.Dispose();
        return blobAsset;
    }

    protected override void AttachToEntity(Entity e, EntityManager dstManager, GameObjectConversionSystem conversionSystem) {
        dstManager.AddComponentData(e, new BucketBlob { BlobAsset = ConstructBlob() })
    }
}
```

`BaseBlob<T>` must implement an `ISystemStateComponentData` alongisde and `IDisposable`. Additiionally, there are abstract functions 
for you to implement:

* `BlobAssetReference<T> ConstructBlob()`
* `void AttachToEntity(...)`

`BaseBlob<T>` implements `IConvertGameObjectToEntity` and subsequently calls 

* `AttachToEntity(...)`
* `dstManager.AddComponent(entity, typeof(UnmanagedMemTag))` to add the `UnmanagedMemTag` to the entity

The purpose of `AttachToEntity(...)` is to allow you to call `ConstructBlob()` and create the blob asset that is linked 
to the entity, giving you the same power within the conversion workflow.