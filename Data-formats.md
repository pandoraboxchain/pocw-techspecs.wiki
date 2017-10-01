# IPFS files for contracts

Data entity contracts link to corresponding file with metainformation stored in IPFS. These must be JSON files with the following format:

## Kernels

```
{
    model: String, // IPFS address of JSON file with serialized Keras model
    weights: String, // IPFS address of HDF5 file with weights
}
```

## Datasets

```
{
    batches: [
      String, // IPFS address of HDF5 batch with serialized data
      ...
    ]
}
```

